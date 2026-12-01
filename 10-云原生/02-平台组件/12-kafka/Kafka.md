---
tags:
  - 平台组件
  - kafka
  - 消息队列
  - 事件流
  - 教学
created: 2026-11-30
---

# 📨 Kafka

> 故事线：异步化解耦的五种通用病 → Kafka 的解（一份追加日志：写一次、各消费组自持位点）→ 概念与整体架构（名词 → 架构图 → 分区与消费组的规矩 → 一次投递的接力 → 凭什么扛得住）→ 按生产形态起 3 broker 集群、建三个 topic、跑通多个消费组，把名词全用一遍 → 一句公式、两条路径、角色总表。客户端示例统一用 **franz-go**（`twmb/franz-go`），broker 按 **KRaft 模式** 讲。

## 一、为什么要引入

### 1.1 五种通用的病

把问题抽象成一件事：**系统里产生了一条数据 / 事件，有多个下游都需要它**。不垫中间层，就只能让产生方挨个直连调用，或者写张表让别人轮询——根子在于**"发生了件事"和"谁需要它、处理到哪了"被绑在同一个调用栈里**，病共有五条：

| # | 痛点 | 本质 | 通用方向 |
|---|---|---|---|
| 1 | 同步阻塞、响应慢、级联雪崩 | 调用链串行，下游超时拖死上游；上游耗时 = 下游之和，下游越多越慢 | **异步化**：核心链路同步做完，非核心丢进队列，发完即走 |
| 2 | 服务强耦合，改一个动全身 | 生产者必须知道消费者是谁、在哪、有几个；加一个下游就得改生产端 | **解耦**：生产者只往队列写，消费者自行订阅，双方互不感知 |
| 3 | 流量洪峰打穿数据库 | 生产与消费能力不匹配，生产端不受控；下游只按均值容量设计 | **削峰填谷**：队列当缓冲区，消费者按自身能力匀速消化 |
| 4 | 分布式事务难做 | 多服务写多库无法保证同时成功，失败又没处安全重试 | **最终一致性**：本地事务 + 消息投递，消费者重试直到成功 |
| 5 | 无法独立扩缩容 | 生产者与消费者的生命周期、容量绑在一起，扩一方要动另一方 | **弹性伸缩**：消费者按队列堆积量独立扩容，生产者无感 |

### 1.2 Kafka 的解：追加日志 + 各自位点，五种病一次治

Kafka 的中间层只有一个物件：**topic——只能追加、不原地改写、落在 broker 磁盘上按保留策略清理的分区日志**；生产端往里写，消费组各自记着自己的位点来读。

```mermaid
flowchart LR
    P["生产者<br/>只 append，拿到 ack 就返回"]
    P -->|"写入"| L["topic：分区日志<br/>只追加、不原地改写<br/>offset → 0 1 2 3 4 5 6 7 8 9<br/>按 retention 清理，不因被读而消失"]
    L -->|"自持位点 = 5"| A["消费组 A"]
    L -->|"自持位点 = 9"| B["消费组 B"]
    L -.->|"新加下游"| C["消费组 C<br/>生产端零改动"]
```

落到那五种病上：

| # | Kafka 靠什么治好 |
|---|---|
| 1 同步阻塞 | 调用链在 broker 处断开：生产端只 append，下游耗时与它无关 |
| 2 强耦合 | 双方只认 topic 名；新下游起个新消费组订阅即可，**生产端零改动** |
| 3 流量洪峰 | 事件先落盘排队（顺序写 + 页缓存），队列深度看磁盘容量而不是内存大小，堆得再多也不会把进程撑爆；消费端按自身能力匀速拉 |
| 4 分布式事务 | 本地事务 + 发一条事件，消费端重试到成功（要严格"要么都成"还得配 outbox 表或 Kafka 事务）；`acks` + `min.insync.replicas` 只管一件事：写进 broker 的事件不丢 |
| 5 独立扩缩容 | 消费并行度以分区数为上限：实例不够加实例，分区不够加分区，生产端全程无感 |

**一句话**：所有解法都来自同一个动作——把"要通知谁、谁处理到哪了"从调用栈里搬出来，交给一份公共日志记账。

## 二、概念与整体架构

### 2.1 先把名词钉住

- **Broker** = 一个 Kafka 进程（节点的抽象，K8s 里就是一个 Pod），承载若干分区的副本；"集群"就是若干 broker 的集合。
- **Topic** = 逻辑分类名，可以跨多个 broker，也可以只在一个 broker 上；它只是分区的命名空间，**本身不参与并行与复制**。
- **Partition** = topic 的分片，每个分区各存一部分数据；**顺序、并发、复制、迁移全以分区为单位**。
- **Replica** = partition 的一份拷贝（`--replication-factor` 就是这个数），分两种角色：
  - **Leader replica** → 处理该分区的一切读写，生产端只往它写；
  - **Follower replica** → 只从 leader 拉日志追平、不接客户端请求；leader 挂了只有它有资格继任。
  - **ISR** = 此刻还跟得上 leader 的那批副本（**含 leader 自己**）。判据不是"落后几条"，而是时间：落后超过 `replica.lag.time.max.ms`（默认 30 秒）就被踢出，之后追回来再重新加入。`acks=all` 等的就是这个集合。
- **Segment** = partition 在磁盘上的落地形式：若干段文件顺序追加，配稀疏索引好按 offset 定位；过期清理整段整段地删，不是逐条抹掉。对外写入永远只追加——`cleanup.policy=compact` 是后台把同 key 的旧记录合并成只留最后一条，于是"一个 topic 当状态表用"才成立（后面的 `user-profile` 就是这么用的）。

几个协作角色：

| 名词 | 一句话 | 谁持有 |
|---|---|---|
| **Offset** | 消息在分区内的单调递增下标，跨分区没有全局意义 | 生产端收到、消费端提交 |
| **Record Key** | 可选路由键，`hash(key) % 分区数` 决定落哪个分区，从而决定"谁和谁有序"；不带 key 就由客户端自己挑分区，也就谈不上"谁和谁有序" | 生产端 |
| **Consumer / Consumer Group** | 实例 = 一个消费进程；组 = 一份独立位点，**同组内一个分区同一刻只派给一个成员**，组与组彼此独立 | 消费端进程 + broker 协调 |
| **Controller** | KRaft quorum 里当选的那台 broker：分区 leader 选举、副本重分配、元数据广播 | 集群（多数存活才可用） |
| **Group Coordinator** | 负责某个组的再均衡编排与位点提交的那台 broker | 某台 broker 兼任 |

**Controller 与 KRaft**：早期 Kafka 把集群元数据托管给 ZooKeeper，controller 只是 ZK 上的一个临时节点，换人要等 ZK 会话超时。KRaft 把元数据本身做成一份 Raft 复制的日志（`__cluster_metadata`，落在 controller 的 `log.dirs` 里），ZooKeeper 整个删掉（4.0 起已无 ZK 模式）——少养一个系统；切主不再等会话超时，元数据按批增量下发，单集群能管的分区数从 ZK 时代实践里的数万级抬到官方设计目标的百万级。

### 2.2 整体架构

图例：**★ = leader replica，○ = follower replica**。

```mermaid
flowchart TB
    P["生产者<br/>produce(topic, key, value)<br/>按 hash(key) 选分区，只连 leader"]

    subgraph CLU["Kafka 集群（KRaft，broker 兼任 controller）"]
        direction TB
        T["Topic order = p0 + p1 + p2<br/>3 分区 × 3 副本"]
        T2["Topic pay = q0 + q1<br/>2 分区 × 2 副本"]
        B1["Broker 1<br/>order：p0 ★ / p1 ○ / p2 ○<br/>pay：q0 ★（兼任 Group Coordinator）"]
        B2["Broker 2<br/>order：p1 ★ / p0 ○ / p2 ○<br/>pay：q0 ○ / q1 ★"]
        B3["Broker 3<br/>order：p2 ★ / p0 ○ / p1 ○<br/>pay：q1 ○"]
        T -->|"各分区各有 leader"| B1
        T --> B2
        T --> B3
        T2 -->|"只画 leader 落点"| B1
        T2 --> B2
    end

    G1["消费组 A：订阅 order<br/>3 个实例，一人一个分区"]
    G2["消费组 B：订阅 order<br/>1 个实例，包揽三个分区"]
    G3["消费组 C：订阅 pay<br/>2 个实例，一人一个分区"]

    P -->|"写入"| T
    B1 -->|"消费端主动拉"| G1
    B2 --> G1
    B3 --> G1
    B2 --> G2
    B1 --> G3
    B2 --> G3
    G1 -->|"提交位点"| B1
```

真正存数据、被复制、被消费的是 p0/p1/p2 这样的分区，分区数与副本数每个 topic 自己定（order 3×3、pay 2×2），所以同一批 broker 上并排躺着两个 topic 的副本。每台 broker 同时是某些分区的 ★、某些分区的 ○，★ 打散得越均匀负载越平（`kafka-topics.sh --describe` 一眼就能看）；controller 和 Group Coordinator 也一样由 broker 兼任，不额外占机器（`process.roles=broker,controller`），于是一次读写只找分区 leader、一次提交只找本组的 coordinator。消费端一个下游一个组：A、B 都订阅 order，C 只订阅 pay，各组位点互不相干。

### 2.3 分区：顺序与并发的唯一单位

- **有 key**：`partition = hash(key) % 分区数`，同 key 永远同分区 → 分区内按 offset 严格有序；不同 key 之间**不保证顺序**（同分区内跨批次重试也可能乱序，开了生产端幂等才不会）。要全局有序只能 1 个分区，等于放弃并行。
- **无 key**：客户端自己挑分区（Java 新版按批次粘性，franz-go 偏随机 / 按负载），只求摊匀，吞吐优先。
- **加分区不是无损扩容**：除数一变，已有 key 就被重新映射，"同一实体落同一分区"从此断档——只有不依赖跨分区顺序（或自己按事件时间归并）的下游才敢加。分区数**只能增不能减**。
- **分区数是这个 topic 消费并行度的天花板**：想在消费侧提并行度，只能加分区。

### 2.4 消费组：多个实例不等于重复消费

```mermaid
flowchart LR
    subgraph TOP["一个 topic 的 3 个分区"]
        L0["p0"]
        L1["p1"]
        L2["p2"]
    end
    subgraph G1["消费组 A：3 个实例"]
        C1["实例 1"]
        C2["实例 2"]
        C3["实例 3"]
    end
    subgraph G2["消费组 B：1 个实例"]
        D1["实例 1"]
    end
    L0 --> C1
    L1 --> C2
    L2 --> C3
    L0 --> D1
    L1 --> D1
    L2 --> D1
```

同一份日志被两个组各读一遍：A 组三个实例一人一个分区（并行度拉满），B 组一个实例吃下全部分区——同一份数据既能喂数仓又能建索引，谁也不挡谁。

三条铁律：

1. **分区在同组内只属于一个成员（消费者实例）** → 消费并行度 = min(实例数, 分区数)，实例多于分区就有多余的空转；
2. **不同组各自维护 offset** → 同一份日志可被任意多个下游独立消费、独立回溯；
3. 组内成员增减 / 订阅变化 / 成员超时都会触发 **rebalance**（把这个组的分区重新分一遍）。切换的瞬间旧成员手上那批可能还没处理完、新成员已按上次提交的位点重拉 → **短暂的重复消费**，所以处理逻辑必须幂等：同一个 offset 来两次也只能生效一次。

另外两点：

- **消费永远是拉**，broker 从不推：下游慢了就少拉，压力不会顶回生产端——"削峰"就是这么来的；代价是实时性受 poll 间隔与长轮询超时限制。
- **一个实例管多个分区时，分区之间可以并行甚至乱序**，有序性只在分区内成立。要"同一实体按序处理"，得生产端用 key 钉住分区、消费端对该分区串行，两者同时做到。

### 2.5 一次投递怎么接力

全程 17 步：① ② 问路，③ ⑥ 生产端攒批，⑦ ⑩ 写入与副本确认，⑪ ⑫ 入组分配，⑬ ⑰ 拉取、处理、提交位点。⑩ 分成功与超时两条路，超时后的重试是重复消费的来源之一。

```mermaid
sequenceDiagram
    participant PR as 生产者进程
    participant B1 as Broker 1<br/>p0 的 leader，本例兼任 Group Coordinator
    participant B23 as Broker 2 / Broker 3<br/>p0 的 follower
    participant CS as 消费组实例

    PR->>B1: ① bootstrap：连任一 broker，发 Metadata 请求
    B1-->>PR: ② 元数据（order 三个分区各自的 leader 地址）
    Note over PR: ③ 序列化 key / value<br/>④ 有 key 才 hash(key) % 分区数 定位分区<br/>⑤ 记录写进 RecordAccumulator 缓冲区
    Note over PR: ⑥ 攒够 batch.size 或等满 linger.ms，Sender 线程取出成批发送
    PR->>B1: ⑦ ProduceRequest（topic=order，partition=p0，一批记录）
    B1->>B1: ⑧ 顺序追加 order-0 的 Segment 文件（写页缓存即算落盘）
    Note over B1: topic 只是分区目录的归组名，落盘、复制、迁移的单位都是分区
    B23->>B1: ⑨ Fetch 追平日志（掉队超 30 秒就出 ISR）
    alt ISR 全部追平
        B1-->>PR: ⑩ ProduceResponse（acks=all 才算成功，带 offset）
    else 超时仍没等齐
        B1-->>PR: ⑩ 返回错误，客户端重试（此时可能已写成功，于是出现重复）
    end

    CS->>B1: ⑪ JoinGroup（组名 + 订阅 order）
    B1-->>CS: ⑫ SyncGroup 分配方案（实例 1 负责 p0，从已提交位点续读）
    Note over CS,B1: 该组第一次消费、没有已提交位点时，按 auto.offset.reset 选 earliest 或 latest
    Note over CS,B1: 入组之后按 heartbeat.interval.ms 持续续约，成员增减或心跳超时就会触发再均衡，⑪ ⑫ 重来
    CS->>B1: ⑬ FetchRequest（order / p0，offset=42）
    Note over B1,CS: 长轮询（无新数据就 hold 到 fetch.max.wait.ms 再返回空批次）
    B1-->>CS: ⑭ 消息批次（按稀疏索引定位段文件，sendfile 零拷贝）
    Note over CS: ⑮ 反序列化 + 业务处理
    CS->>B1: ⑯ Commit(offset=87)
    Note over CS,B1: 提交的键是（组名 + topic + 分区），写进 __consumer_offsets，它也是个 topic
    CS->>B1: ⑰ 下一轮 poll（回到 ⑬）
```

三处容易混：

- **② 之后不必每条都问元数据**：路由表缓在客户端，只对 leader 直连写；分区 leader 变了（那台 broker 挂了，或被 controller 换人）才会在下一次请求里报 `NOT_LEADER_FOR_PARTITION`，客户端刷新元数据重来（Java 客户端另有 `metadata.max.age.ms`，默认每 5 分钟兜底刷新一次）。`advertised.listeners` 正是 ② 里返回的地址，配错就连不上；
- **⑪ ⑫ 的 Coordinator 与 ⑦ ⑬ 的 leader 是两种角色**，只是恰好落在同一台 broker 上：Coordinator 是"这个组对应的那个 `__consumer_offsets` 分区的 leader 所在 broker"（`__consumer_offsets` 默认 50 个分区，按组名散到其中一个），管再均衡和收位点；分区 leader 管业务日志的读写。换个组名，Coordinator 很可能就是另一台机器；
- **⑯ 的位点只说明"读到哪"，不说明"处理成功没"**：像图上先处理再提交，崩在中间就会重读一遍；反过来先提交再处理，崩了就永久跳过一批。自动提交把这条线交给定时任务，位置更不由你控制。

"没等齐"分两种，后果完全不同：

- **ISR 已经缩到少于 `min.insync.replicas`**：leader 直接**拒收**，报 `NOT_ENOUGH_REPLICAS`，数据没写进去。这是闸门，宁可不服务也不假装安全（默认 `min.insync.replicas=1`，等于没闸门，要自己抬到 2）。
- **写进去了，但副本没在 `request.timeout.ms` 内追平**：报 `NOT_ENOUGH_REPLICAS_AFTER_APPEND`——**leader 上已经有了**。客户端按重试再发一遍，于是同一件事落两条，这就是重复消费最主要的一个来源。

**⑧ 只写进页缓存就算 ack**，刷盘由 OS 后台做（Kafka 不强制 fsync）——单机掉电不丢数据，靠的是"另外两份副本在别的 broker 上"，不是靠这台自己硬扛。

### 2.6 这套结构凭什么扛得住

吞吐是这套结构换来的默认结果，不是调出来的：

| 设计 | 白赚了什么 | 付了什么 |
|---|---|---|
| 分区切开 | 写、复制、消费天然 N 路并行，扩吞吐就是加分区 | 分区数是消费并行度的天花板；每个分区还要吃 broker 的 fd、线程、内存和一份元数据 |
| 只追加的日志段 | 磁盘只做顺序写，和随机写差一到两个数量级——这是敢拿磁盘当缓冲队列的前提；进程崩了重启只需截断尾部没写完的段，不必扫全表重建索引 | 不能按内容查、不能原地改，只能顺序读 + 稀疏索引定位 |
| 用 OS 页缓存，不自建缓存 | 热数据就是页缓存，broker 重启它还在；同一份数据不会在内核与进程里各存一遍 | 冷读要碰磁盘；脏页何时回写由 OS 定，得留意系统参数 |
| `sendfile` 零拷贝 | 发送时数据不进用户态，少几趟内核与用户态之间的来回拷贝 | 一旦要加密（TLS）或转换消息格式就退化成普通拷贝 |
| 攒批 + 拉取 | 多条记录拼成一个批次一次往返，网络、磁盘、压缩都按块干活；消费者自己定节奏 | 延迟换吞吐，`linger.ms` 越大越省也越慢 |

右边那一列就是它的边界：要按内容查、要原地改、要逐条 ACK 与延迟投递、要优先级队列、要毫秒级小批量，追加日志做不好。

## 三、生产形态的骨架：跑一遍

按生产形态给：多 broker、每分区 3 副本（同一分区的副本一定落在不同 broker 上，所以副本数不能多于 broker 数）、多 topic 多分区、多消费组。示例走 `PLAINTEXT` 且不认证，只为跑通骨架；真实集群还要配 TLS、SASL 与 ACL。

**① 起集群**——3 台 broker **全兼任 controller**（3 节点 quorum，挂 1 台能自动切主）。配置只写一份，三台只差 `node.id` 和 `advertised.listeners`。注意 `#` 只能整行注释——Java Properties 会把行尾文字算进值里：

```properties
# config/kraft/server-1.properties —— kafka-2 / kafka-3 各拷一份，只改下面标出的两行
# 一个进程同时跑两个角色；三台都是 voter（Raft 多数 = 2），挂 1 台仍能选出新的 active controller
process.roles=broker,controller
# 全集群唯一编号（controller 与 broker 共用编号空间），须与 voters 左边的数字一致；kafka-2 填 2、kafka-3 填 3
node.id=1
# controller 名单，格式 node.id@host:controller端口，只列 controller 不列 broker
# 三台必须写完全相同的一行：静态写法下这是唯一的成员来源，写不一致就是各建各的 quorum
# 新版本（3.7 引入，4.0 起成熟）还有另一种写法：不列死名单，改配 controller.quorum.bootstrap.servers=kafka-1:9093,...，成员由集群自己维护（增删 controller 不必全员改配置重启）
controller.quorum.voters=1@kafka-1:9093,2@kafka-2:9093,3@kafka-3:9093
# 本机监听的端口：9092 收发数据（客户端与 broker 间复制都走它），9093 只走 controller 选举与元数据复制
listeners=PLAINTEXT://:9092,CONTROLLER://:9093
# 注册进元数据的对外地址：客户端和其他 broker 按它回连本机，必须可解析可连通（写错就是客户端拿到一个连不上的地址）
# kafka-2 / kafka-3 填各自的主机名（与 node.id 就是那两处差异）
advertised.listeners=PLAINTEXT://kafka-1:9092
# 沿用默认监听器名 PLAINTEXT / CONTROLLER，故 controller.listener.names、inter.broker.listener.name、listener.security.protocol.map 都可省
# 段文件根目录；本台的元数据日志副本 __cluster_metadata 也落在这里
# cluster.id 不写在配置里：format 把它写进本目录的 meta.properties，启动时与 quorum 不一致会拒启
log.dirs=/var/kafka-logs
```

```bash
# 先格式化：cluster.id 三台必须一致，只生成一次、拷给另外两台
CLUSTER_ID=$(kafka-storage.sh random-uuid)
kafka-storage.sh format -t $CLUSTER_ID -c config/kraft/server-1.properties   # 另外两台换各自配置

# 起 3 台（每台一条，-daemon 后台）：冷启动要先起够多数（3 台里至少 2 台），否则选不出 controller
kafka-server-start.sh -daemon config/kraft/server-1.properties
kafka-server-start.sh -daemon config/kraft/server-2.properties
kafka-server-start.sh -daemon config/kraft/server-3.properties

BOOT=kafka-1:9092,kafka-2:9092,kafka-3:9092
```

**在做什么**：只干一件事——让三台认出彼此、算成一家人（voters 一致 + cluster.id 一致 + 地址互相可达）；副本数与送达契约不在这里定，前者建 topic 时给 `--replication-factor`，后者在生产端配 `acks`。3 个 voter 换来**控制面自愈**：任一节点挂了，剩余两台过半即选出新 active controller，由它把失去 leader 的分区从 ISR 里提主（选主只能由 controller 做，voter 越少控制面越脆）。

**② 建 topic**——按用途建三个：

```bash
# 事件流
kafka-topics.sh --bootstrap-server $BOOT --create --topic user-events \
  --partitions 12 --replication-factor 3 --config retention.ms=604800000

# 状态流：每个 key 只留最新值
kafka-topics.sh --bootstrap-server $BOOT --create --topic user-profile \
  --partitions 6 --replication-factor 3 --config cleanup.policy=compact

# 日志流：保留更久
kafka-topics.sh --bootstrap-server $BOOT --create --topic audit-log \
  --partitions 6 --replication-factor 3 --config retention.ms=2592000000
```

**在做什么**：分区数框住所有下游的并行度上限，保留策略决定这份日志是事件流还是状态表。

**③ 生产端**——一个 client 写多个 topic：

```go
cl, err := kgo.NewClient(kgo.SeedBrokers("kafka-1:9092", "kafka-2:9092", "kafka-3:9092")) // 默认 acks=all + 幂等
if err != nil {
    log.Fatal(err)
}
defer cl.Close()

errs := cl.ProduceSync(ctx,
    &kgo.Record{Topic: "user-events", Key: []byte(uid), Value: evt}, // 带 key → 同一实体落同一分区 → 有序
    &kgo.Record{Topic: "audit-log", Value: line},                   // 不带 key → 客户端自己挑，摊匀
)
if errs.FirstErr() != nil {
    slog.Error("produce failed", "err", errs.FirstErr())
}
```

**在做什么**：只往 topic 追加，拿到 ack 就返回，生产端不认识任何消费者。

**④ 消费端**——同一份代码按参数变成不同消费组：

```go
func main() {
    group := flag.String("group", "", "消费组名 = 位点的命名空间")
    topics := flag.String("topics", "", "逗号分隔，一个组可订阅多个 topic")
    flag.Parse()

    cl, err := kgo.NewClient(
        kgo.SeedBrokers("kafka-1:9092", "kafka-2:9092", "kafka-3:9092"),
        kgo.ConsumerGroup(*group),
        kgo.ConsumeTopics(strings.Split(*topics, ",")...),
        kgo.OffsetNewest(),      // 相当于 auto.offset.reset=latest，只在组内没有已提交位点时生效
        kgo.DisableAutoCommit(), // 处理完再交位点
    )
    if err != nil {
        log.Fatal(err)
    }
    defer cl.Close()

    for fs := cl.PollRecords(ctx, 200); !fs.IsDead(); fs = cl.PollRecords(ctx, 200) {
        if err := handleAll(ctx, fs.Records()); err != nil {
            slog.Warn("handle failed, not committing", "err", err) // 不交位点 → 下轮重拉，所以 handle 要幂等
        } else if err := cl.CommitRecords(ctx, fs.Records()...); err != nil {
            slog.Error("commit failed", "err", err)
        }
    }
}
```

```bash
# 实例 = 消费组里的一个消费者成员（group member）：同一个 group.id、跑同一份代码的独立进程
# 下面每条命令都要按注释的份数并行起多个进程（K8s 里就是 Deployment 的 replicas）
go run ./consumer -group=dw-load      -topics=user-events               # 起 12 实例 / 12 分区：一人一个
go run ./consumer -group=search-index -topics=user-events               # 起 4 实例 / 12 分区：每人摊 3 个
go run ./consumer -group=cache-warm   -topics=user-events,user-profile  # 起 3 实例 / 12+6 分区：每人摊 6 个
go run ./consumer -group=audit-sink   -topics=audit-log                 # 起 3 实例 / 6 分区：每人摊 2 个
```

**在做什么**：一个下游一个组，一个组一份独立位点；实例数就是组内成员数——`dw-load` 12 实例对 12 分区刚好一人一个，`search-index` 4 实例摊 12 个分区、一人 3 个。

**⑤ 核对形态**：

```bash
kafka-topics.sh --bootstrap-server $BOOT --describe --topic user-events | head -4
# Topic: user-events  PartitionCount: 12  ReplicationFactor: 3  Configs: cleanup.policy=delete,retention.ms=604800000
#     Topic: user-events  Partition: 0  Leader: 1  Replicas: 1,2,3  Isr: 1,2,3
#     Topic: user-events  Partition: 1  Leader: 2  Replicas: 2,3,1  Isr: 2,3,1
```

| 用途 | topic | 分区 × 分区副本数 | 保留 | 订阅它的消费组（消费者实例数） |
|---|---|---|---|---|
| 事件流 | `user-events` | 12 × 3 | delete 7d | `dw-load`(12)、`search-index`(4)、`cache-warm`(3) |
| 状态流（CDC 灌入） | `user-profile` | 6 × 3 | compact | `cache-warm`(3) |
| 日志流 | `audit-log` | 6 × 3 | delete 30d | `audit-sink`(3) |

**在做什么**：确认每个分区的 leader 打散在三台节点上（没堆在一起），并把这张规格表定成上线评审的对象。

**⑥ 验证与演练**：

```bash
# 多组独立：换个 --group 就是另一套进度，同一批分区上的 CURRENT-OFFSET 互不相干
kafka-consumer-groups.sh --bootstrap-server $BOOT --describe --group dw-load
kafka-consumer-groups.sh --bootstrap-server $BOOT --describe --group search-index
# 一个分区一行；CONSUMER-ID 列就是这块分区派给了哪个实例（12 分区 / 12 实例 → 一人一个）
# GROUP     TOPIC        PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG  CONSUMER-ID
# dw-load   user-events  0          128             128             0    consumer-1-a1b2c3
# LAG = LOG-END-OFFSET - CURRENT-OFFSET，就是这个分区还堆着多少条没被消费——消费侧最该盯的一个数

# 重放：把一个已停掉的组的位点倒回最早，重启就从头再读一遍
kafka-consumer-groups.sh --bootstrap-server $BOOT --group search-index \
  --topic user-events --reset-offsets --to-earliest --execute

# 容灾：停掉一台（连带少一个 voter，剩 2 台过半仍能选主、提 leader）
ssh kafka-2 'kafka-server-stop.sh'
kafka-topics.sh --bootstrap-server $BOOT --describe --under-replicated-partitions
```

**在做什么**：确认三件事——多个组各读各的、位点能倒回去重放、挂一台既不丢数据也不停服（controller 和分区 leader 都自动切）。

## 四、总结

**Kafka = 分布式日志系统**。Topic 是门面，Partition 管并行，Replica 管可靠，Segment 管存储，Consumer Group 管消费协同，Controller 管集群秩序。业务只看到 Topic + Group，其余全是内部实现细节。两条路径：

```text
写路径：
  Producer → 序列化 → 分区路由（有 key 才 hash(key) % 分区数，无 key 由客户端挑）
    → 攒批（RecordAccumulator）→ 直连 Partition Leader
    → 顺序追加 Segment（写页缓存即算落盘）
    → Follower 主动 Fetch 拉取同步 → ISR 全部确认 → 返回成功

读路径：
  Consumer → 入组拿分配 → poll() → 直连 Partition Leader
    → 零拷贝（sendfile）返回批次 → 反序列化 → 业务处理
    → 手动提交 offset → 存进 __consumer_offsets
```

两条限定：

- **"ISR 全部确认才返回"只在 `acks=all` 时成立**：`acks=1` 只要 leader 写进页缓存就返回（follower 可能一份都没有），`acks=0` 发完就不管——"成功"的强度是生产端参数决定的，不是 broker 天生如此。
- **"其余全是内部实现"不等于碰不到**：分区数与副本数是建 topic 时必须定的，定错只能加不能减；排障要看 `--describe` 的 leader 落点，按位点重放、指定分区写入更是直接操作 partition。准确说法是：**原理不用懂，参数必须懂**。

### 4.1 角色总表

| 角色 | 职责一句话 | 生命周期 | 挂一台会怎样 |
|---|---|---|---|
| Topic / Partition | 事件的分类与分片 | 建了就在，旧段按 retention 淘汰 | 它是被切的对象：controller 从剩余 ISR 里给这些分区选新 leader，读写短暂中断后自复 |
| Replica | leader 接读写，follower 只追日志、等着继任 | 建 topic 时 `--replication-factor` 定份数 | 挂一台只是少一份副本，ISR 缩了照样服务；长期追不上的会被踢出 ISR |
| Segment | 分区的物理载体，顺序追加 + 稀疏索引 | 随分区增长，按 retention 整段删（compact 型合并旧值） | 段跟着副本走，这台盘没了就读别处的副本 |
| Broker | 承载副本、处理读写与复制 | 7×24 有状态集群，数据在本地盘 | 数据不丢（副本在别处）；只有全副本同灭才真丢 |
| Controller（KRaft quorum） | 元数据 + leader 选举 + 副本调度 | quorum 多数存活即可用（3 voter 忍 1 台） | 剩余 voter 里选出新的 active controller，无需人工；多数一起灭才失去控制面，此时数据面照跑 |
| Producer | 按 key 选分区、追加事件 | 按需进程，无状态 | 靠重试 + 幂等；`acks` / `min.insync.replicas` 决定丢不丢 |
| Consumer | 拉取、处理、推进位点 | 组内成员，可动态增减 | 触发再均衡，未提交位点之后的消息会被重放 → 幂等兜底 |
| Consumer Group | 一份独立的消费进度 | 位点存 `__consumer_offsets`（默认保留 7 天） | 停摆超期位点被清；换组名 = 全新进度（重放的入口） |
| Group Coordinator | 编排再均衡、收位点 | 某台 broker 兼任，随 `__consumer_offsets` 分区 leader 迁移 | leader 换人后客户端刷新元数据即可 |

**一句话**：Kafka 把"某件事发生了"做成一份所有下游都能独立读取、可回溯的公共账本；你交出**分区内才有序 + 消费必须幂等 + 有状态集群要养**这三条纪律，换回生产端与全部下游的彻底解耦。
