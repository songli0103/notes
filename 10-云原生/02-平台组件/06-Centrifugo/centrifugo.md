---
tags:
  - 平台组件
  - centrifugo
  - 实时消息
  - WebSocket
  - SSE
  - 教学
created: 2026-11-26
---

# 📡 Centrifugo

> 故事线：自研长连接要还的四笔债 → Centrifugo 的解（把"连接 → 频道 → 送达"整体外包成一个独立服务）→ 概念与协议（名词 → 传输协议族 → 架构图 → 一次双向请求的接力 → 能力边界）→ 生产形态起 Centrifugo、写配置、用 Go 后端与 Go 客户端跑通一条**双向 WebSocket**。客户端 SDK 统一用 **centrifuge-go**，后端注入消息走 **Server API（HTTP）**，按 **Centrifugo v5** 讲。

## 一、为什么要引入

### 1.1 自研长连接要还的四笔债

业务要"服务端事件实时到浏览器/agent"，最直接的做法是自己起一个 WebSocket 服务。但真把它推上生产，会撞上四件事——每件都和业务无关，却件件要写对：

| # | 痛点 | 本质 | 通用方向 |
|---|---|---|---|
| 1 | 扩容即丢消息 | 连接散在多个 Pod，发布打到 Pod B，Pod A 上的客户端收不到 | 跨节点广播：任一节点收到消息都要投递到持有连接的节点 |
| 2 | 断线即丢消息 | 网络抖动重连后，断开期间的消息无处补 | 每频道历史 + 偏移量补发：按序号判断客户端漏了哪几条 |
| 3 | 鉴权与频道权限 | 谁能连、谁能订哪个频道 | 连接 token 校验 + 频道级 ACL |
| 4 | 保活与在线状态 | 半开连接发现不及时、谁在线无从查 | 心跳 ping/pong + presence 在线表 |

归纳：这四件事是**连接基础设施**，和"这条消息是什么意思"没关系，但每个团队都在重复造、反复造错。

### 1.2 Centrifugo 的解：把"连接 → 频道 → 送达"整体外包

Centrifugo 是一个独立的、语言无关的 Go 服务端，专门接管上面这四笔债。它对业务只暴露两个面：

- **对客户端**：维持有状态长连接，管订阅、扇出、心跳、补发；
- **对后端**：提供无状态 **Server API**（HTTP/gRPC），后端"喊一嗓子"把消息注入频道，**自己不持有任何连接**。

```mermaid
flowchart LR
    B["后端业务"] -->|"Server API: publish"| CF["Centrifugo 集群"]
    B -->|"签发连接 JWT"| C["客户端 SDK"]
    C -->|"长连接 connect + subscribe"| CF
    CF -->|"publication 推送"| C
```

四笔债对应到它的四组能力：

| 痛点 | Centrifugo 靠什么回应 |
|---|---|
| 1 扩容丢消息 | **engine**：redis engine 跨节点广播，连接数随节点水平扩 |
| 2 断线丢消息 | **history + recovery**：按 offset/epoch 从补发窗口重放 |
| 3 鉴权与权限 | **JWT / connect proxy** + namespace 级订阅权限 |
| 4 保活与在线 | 内置 **ping/pong** 与 **presence** |

一句话：**它把"连接基础设施"做成一个可水平扩展、语言无关的独立服务**——这是它相对自研、也相对 Socket.IO 这类应用内库的根本差别。

## 二、概念、协议与架构

### 2.1 概念

- **Connection** = 一条客户端长连接；连上后 Centrifugo 发一个 `client_id`，背后是一个用户（JWT 的 `sub`），一个用户可多条连接。
- **Channel** = pub/sub 的单位，本质只是一个字符串：首个订阅者时自动建、末个离开时清，无需预建。
- **Namespace** = 频道名第一个 `:` 前的前缀，是**策略单位**：history、presence、订阅权限都按它配。
- **Publication** = 投进频道的一条消息。

**关键机制**：

| 概念 | 一句话 |
|---|---|
| **Server API** | 后端注入消息的入口：`POST /api/publish` + `X-API-Key`（或 gRPC），无状态、不持连接 |
| **Engine** | 跨节点广播 + history 存储；`memory` 单节点，多副本必换 `redis` |
| **Proxy** | connect/subscribe/publish/refresh/rpc 时反调后端做鉴权或业务，动态但多一跳 |
| **History** | 每频道一小段发布缓冲（`history_size`/`history_ttl`），只用于重连补发 |
| **Presence** | 频道当前在线明细，供后端做门禁/徽标 |

### 2.2 支持的传输协议

所有 transport 都是持久连接，按**能不能在连接上双向收发**分两族：

| 族 | 协议 | 端点 | 默认 |
|---|---|---|---|
| 双向 | **WebSocket** | `/connection/websocket` | **开** |
| 双向 | HTTP-streaming（模拟） | `/connection/http_stream` | 关 |
| 双向 | SSE / EventSource（模拟） | `/connection/sse` | 关 |
| 单向 | uni-websocket | `/connection/uni_websocket` | 关 |
| 单向 | uni-sse | `/connection/uni_sse` | 关 |
| 单向 | uni-http-stream | `/connection/uni_http_stream` | 关 |
| 单向 | uni-grpc | gRPC（独立端口 11000） | 关 |

- **双向**：一条连接既能收推送也能发命令，功能完整（动态订阅、recovery、连接上 RPC），代价是**必须用讲 Centrifugo client protocol 的 SDK**——连接是异步的，要把请求和响应对上、要排队/超时/多路复用订阅。官方 SDK 默认走 WebSocket（JS SDK 可另配 SSE / HTTP-stream）。
- **单向**：连接只下行推，**上行另走一次 HTTP POST**（或绕后端 Server API）。好处是不需要 SDK，浏览器原生 EventSource/WebSocket 就能收；代价是丢掉动态订阅、自动 recovery、连接内 RPC 这些能力。

**保活**：双向模式下 Centrifugo 默认每 `25s` 发一次 ping，要求客户端 `8s` 内回 pong（`ping_interval` 必须大于 `pong_timeout`）。公网入口若中间代理的空闲超时比这更短，连接会被静默掐断——**ping 间隔必须小于代理的空闲超时**。

选型只看在穿透性与是否需要上行：WebSocket 是默认，可能被某些代理拦截或缓冲；SSE 是普通 HTTP（`text/event-stream`），过 NAT/防火墙/代理最稳。默认只开 WebSocket，其余按需 enable，SDK 按连接的 URL 端点自动选传输，业务代码不变。

### 2.3 整体架构

后端与 Centrifugo 之间是**无状态 Server API**，Centrifugo 与客户端之间才是**有状态长连接**——这条分界让后端扩容不牵扯连接迁移，连接层扩容不牵扯业务代码。

```mermaid
flowchart TB
    subgraph BE["后端（Go）"]
        API["业务服务"]
    end
    subgraph CF["Centrifugo 集群"]
        N1["节点 A"]
        N2["节点 B"]
        R[("redis engine")]
        N1 --- R
        N2 --- R
    end
    subgraph CL["客户端（Go / 浏览器）"]
        SDK["SDK 长连接"]
    end
    API -->|"Server API: publish"| N2
    SDK -->|"connect + subscribe"| N1
    N1 -->|"publication"| SDK
```

后端打到任一节点即可（这里画节点 B），engine 负责把消息转到真正持有连接的那台（节点 A）；一条连接固定在建立时选中的那台节点上。反过来说，**用 memory engine 时跨节点广播、history、presence 全都各自困在单节点**——多副本必须换 redis engine，否则不只是跨 Pod 收不到，连重连补发和在线查询都会因为这次漂到了另一台而失效。

拓扑只到"节点"这一格。一台节点内部其实就三块：**入口层**收客户端连接与后端 Server API，**Hub** 记本节点谁订了哪个频道、做本地扇出，**Engine** 负责跨节点。一次 publish 先本地扇出、再经 Engine 广播：

```mermaid
flowchart TB
    CL["客户端"] -->|"长连接"| IN
    BE["后端"] -->|"Server API"| IN
    subgraph NODE["单个 Centrifugo 节点"]
        direction TB
        IN["入口层<br/>持有连接 + 收 Server API"]
        HUB["Hub<br/>本节点订阅表"]
        ENG["Engine<br/>跨节点广播 + history"]
        IN -->|"本地扇出"| HUB
        IN -->|"跨节点"| ENG
    end
    ENG -.->|"redis"| PEER["其它节点"]
```

抓一条主线即可：客户端命令和后端 publish 都从入口层进来，先查 Hub 扇出给本节点的本地连接，再交给 Engine 广播到其它节点（顺带写 history）。**Hub 只管本进程、跨节点那一跳全靠 Engine**——少了它（如 memory engine 单跑），publish 只能覆盖处理请求的那一台。

**两条接入路径的本质区别**——客户端和后端连 Centrifugo 的方式完全不同：

| 谁 | 用什么 | 怎么连 | 端点 | 鉴权 |
|---|---|---|---|---|
| **客户端** | centrifuge-go（官方客户端 SDK） | 常驻 **WebSocket 长连接**：有状态、粘在某节点、断线自动重连 | `/connection/websocket` | 连接 JWT（`token_hmac_secret_key` 验签） |
| **后端** | `net/http` 直调（或 gRPC） | **无状态逐请求**：发完即走、可落任意节点、不持连接 | `/api/publish` 等 Server API | `X-API-Key` |

### 2.4 一次双向请求怎么接力

图里三方对应 **后端(Go) / Centrifugo / 客户端(centrifuge-go)**，只画一条双向主链——签 token、连接、订阅、后端 publish 下行、客户端上行回后端。鉴权两态与断线恢复见下方说明：

```mermaid
sequenceDiagram
    participant BE as 后端 Go
    participant CF as Centrifugo
    participant CL as 客户端 centrifuge-go

    BE->>CL: 1 登录后签连接 JWT sub exp
    CL->>CF: 2 连 WebSocket 带 token
    CF-->>CL: 3 验签通过 connected
    CL->>CF: 4 subscribe chat:room1
    CF-->>CL: 5 subscribed
    BE->>CF: 6 Server API publish
    CF-->>CL: 7 扇出 publication 推给订阅者
    CL->>CF: 8 上行 publish 或 RPC 走同一连接
    CF->>BE: 9 上行交后端 proxy 处理
```

主链之外，还有三点：

- **鉴权两态**：连接/订阅既可走 JWT 预授权（签发时写死 `sub`/`channels`/`exp`，改动要重签），也可走 proxy 动态鉴权（每跳反调后端，即时生效但多一跳）；两种方式客户端都拿不到密钥。
- **上下行语义**：后端 publish 与客户端上行 publish 都是 fire-and-forget，返回成功只代表消息进了引擎、不代表有人收到；只有客户端 **RPC** 是一问一答——Centrifugo 经 rpc proxy 转后端，应答原路回这条连接，别的订阅者收不到。
- **断线恢复**：断线后 SDK 自动重连，靠 namespace 的 `history` + offset/epoch 补发窗口内消息，超窗则 `recovered=false`，交业务全量对账。

### 2.5 能力边界

开箱即用 vs 必须动手：

| 能力 | 开箱 | 要做的改动 |
|---|---|---|
| 海量长连接接入 | ✅ | 选端点 `/connection/websocket` |
| 跨节点广播 | ❌ | 配置 `engine: redis` + Redis 地址 |
| 频道订阅权限 | ❌ | 后端签 JWT 写 `channels`，或 namespace 开 `allow_subscribe_for_client`，或实现 subscribe proxy |
| 断线补发 | ❌ | namespace 开 `force_recovery` + `history_size`/`history_ttl` |
| 在线状态 | ❌ | namespace 开 `presence`，后端调 presence API |
| 持久 / 回放 / 消费组 | ❌ | **不是它的活**，落库或交给 [[Kafka]] |

## 三、生产形态：Go 后端 + Go 客户端跑一条双向 WebSocket

后端 publish 进 `chat:room1`，客户端订上收消息、并沿同一条 WebSocket 往回发一条。密钥仅本地演示，生产换强随机值并走 TLS。

**① 配置 `config.json`**（v5 扁平键）：

```json
{
  "token_hmac_secret_key": "local-demo-secret",
  "api_key": "local-demo-api-key",
  "allowed_origins": ["*"],
  "engine": "memory",
  "namespaces": [{
    "name": "chat",
    "allow_subscribe_for_client": true,
    "allow_publish_for_subscriber": true,
    "presence": true,
    "history_size": 10,
    "history_ttl": "300s",
    "force_recovery": true
  }]
}
```

两个重点：`allow_subscribe_for_client` 等于把该 namespace 对已认证客户端公开（生产改用 JWT `channels` 或 subscribe proxy）；多副本必须把 `engine` 换成 `redis`。

**② 起服务**：

```bash
docker run -d --name centrifugo -p 8000:8000 \
  -v "$PWD/config.json:/centrifugo/config.json" \
  centrifugo/centrifugo:v5.4.0 centrifugo -c /centrifugo/config.json
```

**③ 后端 Go**——签连接 JWT + 用 Server API 注入消息：

```go
const (
	secret = "local-demo-secret" // = token_hmac_secret_key
	apiKey = "local-demo-api-key"
	apiURL = "http://localhost:8000/api/publish"
)

// IssueToken 给用户 42 签连接 JWT（sub + exp）
func IssueToken() string {
	t := jwt.NewWithClaims(jwt.SigningMethodHS256, jwt.MapClaims{
		"sub": "42",
		"exp": time.Now().Add(time.Hour).Unix(),
	})
	s, _ := t.SignedString([]byte(secret))
	return s
}

// Publish 原生 HTTP POST，后端不持有任何连接
func Publish(channel string, data any) error {
	body, _ := json.Marshal(map[string]any{"channel": channel, "data": data})
	req, _ := http.NewRequest(http.MethodPost, apiURL, bytes.NewReader(body))
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("X-API-Key", apiKey)
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	return nil
}
```

调用 `Publish("chat:room1", map[string]any{"text":"hello"})` 即送达所有订阅者（fire-and-forget）。Server API 也可走 gRPC 或 server SDK。

**④ 客户端 Go（centrifuge-go）**——连上、订阅、沿同一条连接往回发：

```go
client := centrifuge.NewJsonClient(
	"ws://localhost:8000/connection/websocket", // 双向端点；过期刷新用 Config.GetToken
	centrifuge.Config{Token: "<后端签发的 JWT>"},
)
defer client.Close()

sub, _ := client.NewSubscription("chat:room1")
sub.OnPublication(func(e centrifuge.PublicationEvent) {
	log.Println("收到:", string(e.Data))
})
sub.OnSubscribed(func(e centrifuge.SubscribedEvent) {
	go sub.Publish(context.Background(), []byte(`{"text":"hi-from-client"}`)) // 上行；回调内发必须起 goroutine，否则死锁
})

client.Connect()
sub.Subscribe()
select {} // 常驻
```

**⑤ 验证**：起后端每几秒 publish 一条 → 客户端持续打印收到；kill 客户端、期间再发几条、在 `history_ttl`（300s）窗口内重启即补收，`recovered=true`。

## 四、总结

| 角色 | 职责一句话 | 挂/丢怎么办 |
|---|---|---|
| Server API | 后端入口，注入消息/查 presence/主动订退，key 鉴权 | fire-and-forget，成功不代表已送达 |
| engine | 跨节点广播 + history 存储 | memory 单节点，多副本必换 redis |
| 频道 / namespace | 字符串路由 + 策略容器 | 未定义 namespace 报 102 |
| Presence | 频道在线明细 | 关掉则不维护，靠后端另查 |
| History / recovery | 重连按 offset/epoch 补发的短窗 | 超窗恢复失败，交业务对账 |
| 传输协议 | 双向(需 SDK，功能全)/单向(免 SDK，仅下行) | 双向靠 ping/pong 保活，间隔须小于代理空闲超时 |

**Centrifugo 是自托管的实时连接总线，接管"连接持有 → 频道路由 → 扇出送达 → 短窗补发"，不接管业务权限决策、持久消费与事件语义；适合想甩掉长连接基础设施的私有化实时推送。**
