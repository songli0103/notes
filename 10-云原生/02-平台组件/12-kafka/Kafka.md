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

> 故事线：异步化解耦的五种通用病 → Kafka 的解（一份追加日志：写一次、各消费组自持位点）→ 按生产形态起 3 broker 集群、建三个 topic、跑通多个消费组 → 回头把八个名词钉在哪一层、分区日志怎么存怎么复制、整条链路怎么接力 → 半夜一台 broker 挂了、消费者又开始 rebalance，消息到底是丢还是重 → 命令速查与新手报错 → 总结与选型边界。客户端示例统一用 **franz-go**（`twmb/franz-go`），broker 按 **KRaft 模式（3.5+ / 4.x，无 ZooKeeper）** 讲；不涉及具体项目，项目用法见 [[Kafka项目实战]]。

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

Kafka 的中间层只有一个物件：**topic——只能追加、不可变、落在 broker 磁盘上按时间过期的分区日志**；生产端往里写，消费组各自记着自己的位点来读。

```mermaid
flowchart LR
    P["生产者<br/>只 append，拿到 ack 就返回"]
    P -->|"写入"| L["topic：分区日志<br/>只追加、不可变<br/>offset → 0 1 2 3 4 5 6 7 8 9<br/>按 retention 过期，不因被读而消失"]
    L -->|"自持位点 = 5"| A["消费组 A"]
    L -->|"自持位点 = 9"| B["消费组 B"]
    L -.->|"今天新加，生产端零改动"| C["消费组 C"]
```

图里三段各说一件事：

- **左边**：生产者只 append，拿到 ack 就返回，它不认识任何消费者；
- **中间**：日志只追加、不可变，按 `retention`（默认 7 天）过期，**不因被读而消失**——所以下游算错了能把位点倒回去重跑（**重放**）；
- **右边**：位点归每个消费组自己，A 读到 5、B 读到 9 互不抢消息；新组 C 只要订阅就能拿到窗口内的全量历史。

落到 1.1 那五种病上：

| # | Kafka 靠什么治好 |
|---|---|
| 1 同步阻塞 | 调用链在 broker 处断开：生产端只 append，下游耗时与它无关 |
| 2 强耦合 | 双方只认 topic 名；新下游起个新消费组订阅即可，**生产端零改动** |
| 3 流量洪峰 | 事件先落盘排队，消费端按自身能力匀速拉；顺序写 + 页缓存 + `sendfile` 零拷贝让缓冲容量以 **TB** 计 |
| 4 分布式事务 | 本地事务 + 发一条事件；`acks` + `min.insync.replicas` 保证送达契约，消费端重试到成功 |
| 5 独立扩缩容 | 消费并行度 = 分区数：加副本消费者或加分区即可，生产端无感 |

**一句话**：所有解法都来自同一个动作——把"要通知谁、谁处理到哪了"从调用栈里搬出来，交给一份公共日志记账。

## 二、生产形态的骨架：先跑起来

骨架就四件事：起集群、建 topic、写生产、起多组消费，再加一步核对、一步演练。全部按生产形态给：多 broker、每分区 3 副本（一个副本占一台 broker，所以副本数不能多于 broker 数）、多 topic 多分区、多消费组。

**① 起集群**——3 节点 KRaft，每台同时承担 broker 与 controller：

```yaml
# docker-compose.yml
x-kafka: &base
  image: bitnami/kafka:3.8
  restart: unless-stopped
  environment: &base-env
    KAFKA_ENABLE_KRAFT: "yes"
    KAFKA_CFG_PROCESS_ROLES: "broker,controller"
    KAFKA_CFG_CONTROLLER_QUORUM_VOTERS: "1@kafka-1:9093,2@kafka-2:9093,3@kafka-3:9093"
    KAFKA_CFG_LISTENERS: "BROKER://:9092,CONTROLLER://:9093"
    KAFKA_CFG_INTER_BROKER_LISTENER_NAME: "BROKER"
    KAFKA_CFG_CONTROLLER_LISTENER_NAMES: "CONTROLLER"
    KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP: "BROKER:PLAINTEXT,CONTROLLER:PLAINTEXT"
    # ---- 生产基线：不自动建 topic，内部 topic 也要三副本，写不到 2 副本就报错 ----
    KAFKA_CFG_AUTO_CREATE_TOPICS_ENABLE: "false"
    KAFKA_CFG_DEFAULT_REPLICATION_FACTOR: "3"
    KAFKA_CFG_OFFSETS_TOPIC_REPLICATION_FACTOR: "3"
    KAFKA_CFG_MIN_INSYNC_REPLICAS: "2"
    KAFKA_CFG_LOG_RETENTION_HOURS: "168"

services:
  kafka-1:
    <<: *base
    environment: {<<: *base-env, KAFKA_CFG_NODE_ID: "1", KAFKA_CFG_ADVERTISED_LISTENERS: "BROKER://kafka-1:9092"}
    volumes: ["./data/k1:/bitnami/kafka"]
  kafka-2:
    <<: *base
    environment: {<<: *base-env, KAFKA_CFG_NODE_ID: "2", KAFKA_CFG_ADVERTISED_LISTENERS: "BROKER://kafka-2:9092"}
    volumes: ["./data/k2:/bitnami/kafka"]
  kafka-3:
    <<: *base
    environment: {<<: *base-env, KAFKA_CFG_NODE_ID: "3", KAFKA_CFG_ADVERTISED_LISTENERS: "BROKER://kafka-3:9092"}
    volumes: ["./data/k3:/bitnami/kafka"]
```

```bash
docker compose up -d
BOOT=kafka-1:9092,kafka-2:9092,kafka-3:9092
```

**在做什么**：把集群拉起来——3 台节点互为副本去处，controller quorum 取奇数，`ADVERTISED_LISTENERS` 是客户端真正回连的地址（写的是容器网内名，业务客户端与集群同网络）。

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

**在做什么**：把三个 topic 的分区数与保留策略一次定清——分区数框住之后所有消费方的并行度，保留策略决定这份日志是事件流还是状态表。

**③ 生产端**——一个 client 写多个 topic：

```go
cl, err := kgo.NewClient(kgo.SeedBrokers("kafka-1:9092", "kafka-2:9092", "kafka-3:9092")) // 默认 acks=all + 幂等
if err != nil {
    log.Fatal(err)
}
defer cl.Close()

errs := cl.ProduceSync(ctx,
    &kgo.Record{Topic: "user-events", Key: []byte(uid), Value: evt}, // 带 key → 同一实体落同一分区 → 有序
    &kgo.Record{Topic: "audit-log", Value: line},                   // 不带 key → 轮询摊满各分区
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
        kgo.OffsetNewest(),      // 只在组内没有已提交位点时生效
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
go run ./consumer -group=dw-load      -topics=user-events               # 12 副本 / 12 分区：一人一个
go run ./consumer -group=search-index -topics=user-events               # 4 副本 / 12 分区：每人摊 3 个
go run ./consumer -group=cache-warm   -topics=user-events,user-profile  # 3 副本 / 12+6 分区：每人摊 6 个
go run ./consumer -group=audit-sink   -topics=audit-log                 # 3 副本 / 6 分区：每人摊 2 个
```

**在做什么**：一个下游一个组，一个组一份独立位点；组内副本数 ≤ 分区数。

**⑤ 核对形态**：

```bash
kafka-topics.sh --bootstrap-server $BOOT --describe --topic user-events | head -4
# Topic: user-events  Partition: 0  Leader: 1  Replicas: 1,2,3  Isr: 1,2,3
# Topic: user-events  Partition: 1  Leader: 2  Replicas: 2,3,1  Isr: 2,3,1
```

| 用途 | topic | 分区 × 副本 | 保留 | 订阅它的消费组（副本数） |
|---|---|---|---|---|
| 事件流 | `user-events` | 12 × 3 | delete 7d | `dw-load`(12)、`search-index`(4)、`cache-warm`(3) |
| 状态流（CDC 灌入） | `user-profile` | 6 × 3 | compact | `cache-warm`(3) |
| 日志流 | `audit-log` | 6 × 3 | delete 30d | `audit-sink`(3) |

**在做什么**：确认每个分区的 leader 打散在三台节点上（没堆在一起），并把这张规格表定成上线评审的对象。

**⑥ 验证与演练**：

```bash
# 多组独立：同一份数据，三份位点
kafka-consumer-groups.sh --bootstrap-server $BOOT --describe --group dw-load
# GROUP     TOPIC        PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG  CONSUMER-ID
# dw-load   user-events  0          128             128             0    consumer-1-a1b2c3

# 重放：把一个已停掉的组的位点倒回最早，重启就从头再读一遍
kafka-consumer-groups.sh --bootstrap-server $BOOT --group search-index \
  --topic user-events --reset-offsets --to-earliest --execute

# 容灾：停掉一台
docker compose stop kafka-2
kafka-topics.sh --bootstrap-server $BOOT --describe --under-replicated-partitions
```

**在做什么**：确认三件事——多个组各读各的、位点能倒回去重放、挂一台不丢数据。

## 三、八个名词站在哪一层

先把第二章那些物件摆成一张完整的架构图：控制流走虚线，数据流走实线。

```mermaid
flowchart TB
    subgraph PRD["生产端（写完就返回，不认识消费者）"]
        direction LR
        PA["业务服务<br/>写领域事件，带 key"]
        PB["CDC / Kafka Connect<br/>写数据库变更"]
    end

    subgraph CLU["Kafka 集群（KRaft，3 broker，无 ZooKeeper）"]
        direction TB
        CTRL["Controller quorum（3 台里选一个 leader）<br/>分区 leader 选举 · 副本重分配 · 元数据广播"]
        subgraph BR1["broker kafka-1"]
            N1["★ leader：user-events p0/p3/p6/p9<br/>　　　user-profile p1、audit-log p2 …<br/>　follower：其他分区的副本<br/>　　　__consumer_offsets p7"]
        end
        subgraph BR2["broker kafka-2"]
            N2["★ leader：user-events p1/p4/p7/p10<br/>　　　user-profile p2、audit-log p0 …<br/>　follower：其他分区的副本<br/>　　　Group Coordinator（dw-load 组）"]
        end
        subgraph BR3["broker kafka-3"]
            N3["★ leader：user-events p2/p5/p8/p11<br/>　　　user-profile p0、audit-log p1 …<br/>　follower：其他分区的副本<br/>　　　__consumer_offsets p19"]
        end
    end

    subgraph CON["消费端：一个下游 = 一个消费组，位点互不影响"]
        direction LR
        G1["dw-load<br/>12 实例"]
        G2["search-index<br/>4 实例"]
        G3["cache-warm<br/>3 实例"]
        G4["audit-sink<br/>3 实例"]
    end

    DST["下游系统：数仓 · 搜索引擎 · 缓存 · 业务库"]

    PRD -->|"① Metadata：问任一 broker 要路<br/>② Produce：直连分区 leader，acks=all 等 ISR 齐"| CLU
    N1 -.->|"③ 副本复制：follower 追 leader，追得上就在 ISR 里"| N2
    N2 -.-> N3
    CTRL -.->|"④ 元数据广播"| BR1
    CON -->|"⑤ Fetch：按自己的位点拉，broker 侧 sendfile 零拷贝"| CLU
    CON -->|"⑥ Commit：位点写进 __consumer_offsets"| CLU
    CON -->|⑦ 落地| DST
```

三句话读完：
- **控制面与数据面分开**：④ 只负责选 leader、搬副本、广播元数据；①②③⑤⑥ 全在数据面，消息不过 controller；
- **集群里没有全局角色**：每台 broker 都是"一部分分区的 leader + 一部分分区的 follower"，★ 打散得越均匀负载越平（第二章 ⑤ 就是去核这个）；
- **两端都只认 topic 与组名**：生产者不知道有谁在消费，消费组之间不知道彼此存在，中间只是一份分区日志。

### 3.1 概念边界

| 名词 | 技术上是什么 | 谁持有 | 职责边界 |
|---|---|---|---|
| **Topic** | 逻辑分类名（`user-events`） | broker 元数据 | 只是分区的命名空间，**本身不是并行单位** |
| **Partition** | 物理分片 = 一串只能追加的段文件 | broker | **顺序、并发、复制、迁移的唯一单位**，一切调优都落在它身上 |
| **Offset** | 消息在分区内的单调递增下标 | 生产端收到 / 消费端提交 | 只在分区内有意义，**跨分区没有全局顺序** |
| **Record Key** | 可选路由键 | 生产端 | 决定落哪个分区（hash），从而决定"谁和谁有序" |
| **Broker** | 一个 Kafka 进程（K8s 里一个 Pod） | 你运维 | 承载若干分区的 leader / follower 副本 |
| **Replica** | 某分区的一份拷贝 | broker | 读写默认都打 **leader**；follower 只追日志做容灾 |
| **Consumer Group** | 共同消费一组 topic 的成员集合 | 消费端 + broker 协调 | **一个分区在同组内同一刻只派给一个成员**；组之间彼此独立 |
| **Controller** | 集群大脑，KRaft quorum 中当选的那台 | broker 进程兼任 | 分区 leader 选举、副本重分配、元数据广播 |

一次投递的分工就四句话：生产端按 key 选分区 → 分区 leader 追加并让 ISR 副本追平 → 消费组成员按自己的 offset 拉取 → 处理完把新 offset 提交回集群。

### 3.2 分区：顺序与并发的唯一单位

- **有 key**：`partition = hash(key) % 分区数`，同 key 永远同分区 → 分区内严格有序；不同 key 之间**不保证顺序**。要全局有序只能 1 个分区，等于放弃并行。
- **无 key**：轮询或按批次粘性分配（`partitioner` 可配），吞吐优先。
- **加分区不是无损扩容**：已有 key 会被重新映射到新分区，历史顺序被打断（只有幂等消费者敢这么干）；分区数**只能增不能减**。
- 分区数的三条隐形天花板：组内消费者数（超出就空转）、文件句柄与磁盘（每分区每副本 = 一组段文件）、controller 元数据规模与 leader 选举耗时。经验算法：**先按"目标吞吐 ÷ 单分区吞吐"定下界，再拿"消费并行度"定上界**，别无脑堆到几百。

### 3.3 消费组：多副本不等于重复消费

```mermaid
flowchart TB
    subgraph BR["3 台 broker（p0/p1/p2 的 leader 打散）"]
        L0["p0 leader @kafka-1"]
        L1["p1 leader @kafka-2"]
        L2["p2 leader @kafka-3"]
    end
    subgraph G1["消费组 dw-load：3 个实例"]
        C1["实例 A ← p0"]
        C2["实例 B ← p1"]
        C3["实例 C ← p2"]
    end
    subgraph G2["消费组 search-index：1 个实例"]
        D1["实例 X ← p0+p1+p2"]
    end
    L0 --> C1
    L1 --> C2
    L2 --> C3
    L0 -.-> D1
    L1 -.-> D1
    L2 -.-> D1
```

（把第二章 `user-events` 的 12 分区等比缩成 3 个：`dw-load` 12 副本→ 3 副本，仍是一人一个分区；`search-index` 4 副本→ 1 副本，仍是实例数少于分区数。）

三条铁律：

1. **分区在同组内只属于一个消费者** → 消费并行度 = min(消费者数, 分区数)，消费者多于分区就是空转副本；
2. **不同组各自维护 offset** → 同一份日志可被任意多个下游独立消费、独立回溯；
3. 组内成员增减 / 订阅变化 / 成员超时都会触发 **rebalance**（分区重新分配）——它是第五章一类故障的主角。

### 3.4 broker 侧内部：日志怎么存、元数据谁管

| 内部件 | 干什么 | 为什么重要 |
|---|---|---|
| **段文件 segment** | 分区日志切成一段段文件（`log.segment.bytes` 默认 1GB）+ 稀疏索引 `.index` / `.timeindex` | **顺序写 + 页缓存 + `sendfile` 零拷贝**是 Kafka 吞吐反直觉的根源；过期删除与压缩都按段整块做，代价恒定 |
| **Leader / Follower** | leader 收发一切读写，follower 持续 `Fetch` 追平日志 | 副本是**分区级** leader，不是 broker 级；各分区 leader 打散到不同 broker 才有负载均衡 |
| **ISR** | 跟得上 leader 的副本集合（`replica.lag.time.max.ms` 默认 30s 内追平） | 写入算不算成功由它决定（见 4.1）；ISR 缩到只剩 leader = 该分区已在裸奔 |
| **Controller + KRaft** | 3.3 预览、**4.0 起彻底移除 ZooKeeper**：controller quorum 用 Raft 维护元数据 topic，并向全体 broker 广播 | 少运维一个有状态依赖，元数据变更与 leader 切换更快 |
| **`__consumer_offsets`** | 内部 topic（默认 50 分区、`cleanup.policy=compact`），存"哪个组读到哪个分区哪个位点" | 位点就是一张普通 KV：提交是幂等的，重复提交不会坏；**组停止消费超过 `offsets.retention.minutes`（默认 7 天）位点被清**，见第六章 |
| **Group Coordinator** | 该组对应 `__consumer_offsets` 分区的 leader 所在 broker | 负责再均衡编排与位点提交；客户端所有协调流量最终都落到某台 broker 的这个角色上 |

### 3.5 部署视角：整条链路怎么接力

```mermaid
sequenceDiagram
    participant PR as 生产者
    participant BR as 任一 broker<br/>元数据面 / Group Coordinator
    participant LD as p0 Leader（kafka-1）
    participant FS as Follower（kafka-2/3）
    participant CS as 消费者<br/>(dw-load 组成员)

    PR->>BR: ① Metadata 请求："p0 的 leader 是谁?"
    BR-->>PR: kafka-1（就是 advertised.listeners 里那个地址）
    PR->>LD: ② Produce(batch, key=uid)
    LD->>LD: ③ 顺序追加段文件（写页缓存即算落盘）
    FS->>LD: ④ Fetch 追平日志
    FS-->>LD: ⑤ 追平 → 留在 ISR
    LD-->>PR: ⑥ Ack(offset=42) ← acks=all 要等 ISR 齐
    CS->>BR: ⑦ JoinGroup / SyncGroup
    BR-->>CS: ⑧ 分配：你负责 p0，从已提交位点开始
    CS->>LD: ⑨ Fetch(offset=42)
    LD-->>CS: ⑩ records[42..]（sendfile 零拷贝）
    CS->>BR: ⑪ Commit(offset=87) → 写进 __consumer_offsets
```

注意 ③：**默认写入只要进页缓存就能 ack**，刷盘由 OS 后台做（Kafka 不强制 fsync）。单台 broker 掉电靠副本兜底；整个机房级灾难要靠跨集群复制（MirrorMaker 2 / 多区域），别指望 `unclean.leader.election`。

K8s 落地就三条：**broker 用 StatefulSet + 每 broker 独立 PVC**（段文件是顺序 IO，网络盘会先崩）、controller quorum 3 或 5 节点、`listeners` 拆内部 Service 与外部 LB 两套并各自配好 `advertised.listeners`；认证走 SASL（SCRAM/mTLS）+ ACL，Bitnami chart 或 Strimzi Operator（`Kafka` CR 里声明 listener、storage、entity operator）都是现成路线。

## 四、不丢、不重、不乱：三条线的取舍

### 4.1 生产端：写几次才算数

| 配置 | 语义 | 代价 |
|---|---|---|
| `acks=0` | 发完不管 | 最快，broker 挂或网络抖动就丢；不能接受丢数据的场景一律别用 |
| `acks=1` | leader 落页缓存即返回 | leader 挂且无人追平 → 丢这批 |
| `acks=all` + `min.insync.replicas=2` + RF=3 | **至少 2 份副本落盘才算成功** | 多一趟复制；ISR 不足时直接报 `NOT_ENOUGH_REPLICAS`（写失败优于丢数据） |
| `retries` + `enable.idempotence=true`（3.0 起默认开） | 网络抖动重发不产生重复：分区内靠 PID + 序列号去重 | 幂等要求 `acks=all`，且 `max.in.flight ≤ 5` 才不破坏分区内顺序；关掉幂等又开重试还可能乱序 |
| `linger.ms` / `batch.size` | 攒批提吞吐 | 换一点延迟（毫秒级），吞吐与延迟的经典交换 |

### 4.2 消费端：位点什么时候交，就决定了投递语义

| 语义 | 怎么做 | 后果 |
|---|---|---|
| at-most-once | 拉到就先提交（自动提交的极端情形） | 崩了不重发 → **丢处理** |
| **at-least-once**（工程默认） | 处理完再 `CommitRecords` | 提交前崩 → **重复消费**，业务必须幂等（唯一键 upsert / 去重表 / 版本比较） |
| 事务精确一次 | 生产端 `transactional.id` + 消费端 `isolation.level=read_committed` | 只在 **Kafka → Kafka**（Kafka Streams / Flink 的 read-process-write）内成立；副作用写 PG / 调 HTTP 不在事务里，仍靠幂等 |

**默认自动提交是新手最大的坑**：`enable.auto.commit=true`（多数客户端默认）时位点按 `auto.commit.interval.ms`（5s）后台提交，**与你是否处理完无关**。要语义可控就显式关掉，在处理循环末尾提交。

### 4.3 保留、压缩与重放

| 手段 | 配置 / 操作 | 用途 |
|---|---|---|
| 按时间/大小删旧段 | `retention.ms`（默认 7d）/ `retention.bytes` | 事件流基线；**消息不因被消费而删除** |
| 日志压缩 | `cleanup.policy=compact` | 每个 key 只留最新值 → 变更日志、维表/配置同步（关系库的"当前态"投影） |
| 重放 | 起新组 + `auto.offset.reset=earliest`；或 `kafka-consumer-groups.sh --reset-offsets --to-datetime … --execute` | 索引重建、下游 bug 修完补数据 |
| 长保留出集群 | 分层存储 Tiered Storage（KIP-405，3.6+ 起逐步转正）/ MirrorMaker 2 | 不再靠本地盘硬撑几十天；顺带跨集群容灾 |
| 重试与死信 | 消费端自建模式：主 topic → retry topic（按延迟分级）→ DLQ topic | Kafka **没有** SQS 式可见性超时、延迟投递、优先级队列，这些只能自己做 |

## 五、半夜出事：一台 broker 崩 & 消费者 rebalance

前面都是顺利路径，这一章看不顺利时它怎么自处。

### 5.1 一台 broker 挂了

接力顺序：controller 检测到该 broker 失联 → 对**它承载 leader 的那些分区**，从剩余 ISR 中选新 leader → broker 更新元数据 → 客户端刷新路由重连 → 读写恢复（中断通常亚秒到数秒）。数据本身不丢，因为副本在别的机器上。

| 现象 | 机制 | 处置 |
|---|---|---|
| 写入报 `NOT_ENOUGH_REPLICAS` | `acks=all` + `min.insync.replicas=2`，但 ISR 只剩 1 | 这是"宁可写失败也不丢"的预期行为；先修副本，不要急着降配置 |
| 监控显示 Under-Replicated Partitions（URP）> 0 | 有分区的副本没在 ISR 里 | 查那台 broker 的盘满 / GC 停顿 / 网络；**URP 长期不为 0 = 集群在裸奔** |
| ISR 全灭（所有副本同灭） | 同机架 / 同盘 / 同可用区一起挂 | 打开 `unclean.leader.election.enable=true` 可让落后的非 ISR 副本上位——**保可用但丢已确认写入**，默认 false；这是可用性 vs 完整性的显式抉择 |
| 恢复后 leader 全集中在少数 broker | 回来的机器只有 follower 身份 | `auto.leader.rebalance.enable`（默认开）会定期把 leader 切回首选节点；也可手工 `kafka-leader-election.sh` |
| 单机房全丢 | 三副本调度在同一机架 | `broker.rack` + 副本跨机架分布，或跨可用区部署 |

和 [[Redis]] 对照着记最好：**Redis 主从复制是异步的，故障切换必然存在丢数据窗口；Kafka 用 ISR + `acks` + `min.insync.replicas` 把"最多丢多少"变成一份可配置的契约**——这正是专业事件流平台的价值所在。

### 5.2 rebalance：并发消费带来的两类事故

触发时机：成员加入 / 退出（含优雅关闭）、订阅的 topic 分区数变化、`session.timeout.ms`（默认 45s）内心跳断、**`max.poll.interval.ms`（默认 5min）内没回来 poll**。

```mermaid
sequenceDiagram
    participant CA as consumer A
    participant GC as Group Coordinator
    participant CB as consumer B

    CA->>GC: 处理 p1 太慢，超时被踢 / 或主动 LeaveGroup
    CB->>GC: 触发 Rebalance（JoinGroup）
    GC->>GC: 重新分配：p1 从 A 转给 B
    GC-->>CA: 新方案（A 不再拥有 p1）
    GC-->>CB: 新方案（B 从上次提交位点重拉 p1）
    Note over CA,CB: 窗口期：A 手上那批还在处理<br/>B 已重新开始消费同一分区 → 重复
    CA->>GC: Commit（可能被拒：generation 已过期）
```

| 问题 | 根因 | 对策 |
|---|---|---|
| **rebalance 风暴**（日志刷 `Rebalance in progress` / `Member … has been evicted`，LAG 暴涨） | 单批处理耗时超过 `max.poll.interval.ms`；或 `max.poll.records` 太大 | **先解决"慢"，别先调参数**：调小批量、把 IO 密集的处理并发化（注意顺序与位点提交）、确实需要久就调大 `max.poll.interval.ms` |
| 切换瞬间重复消费 | 旧成员手上的活没做完，新成员已按上一位点重拉 | at-least-once 的固有代价 → **业务幂等**是必答项；老协议是 stop-the-world 全组停顿，`CooperativeStickyAssignor` 与 4.x 默认的新消费端协议（KIP-848）改为增量再均衡，抖动明显变小 |
| 每次滚动发布都全组停一次 | 成员每次重启都换身份 | 静态成员 `group.instance.id`（容器用固定 Pod 名），在 `session.timeout.ms` 内回来就不触发再均衡；组首次启动还有 `group.initial.rebalance.delay.ms`（默认 3s）等成员凑齐 |
| 消费者加了但 LAG 不降 | 消费者数 > 分区数，多出来的拿不到分区 | 加分区（注意 3.2 的 key 重映射）或缩容消费者 |

### 5.3 积压（LAG 一路涨）怎么救

按代价从低到高：① 先定性——是生产端异常放大还是消费端变慢（看 broker 入流量与消费单条耗时）；② 消费组扩到分区数、优化批内耗时（把串行 IO 改并发，前提仍是幂等）；③ 加分区（接受 key 重映射带来的顺序扰动）；④ **旁路泄压**：把当前积压转储到新 topic，由新建的消费组慢慢补，老组从末尾继续跟实时流量；⑤ 非关键事件按规则丢弃。**不要靠"重启消费者"缓解**——重启只会触发一轮再均衡，位点还是那些位点。

## 六、命令速查与新手报错

先钉三个反复出现的名词：

| 名词 | 一句话 |
|---|---|
| **LAG** | `LOG-END-OFFSET − CURRENT-OFFSET`，组在该分区落后多少条；连续观测用 Burrow / kafka-exporter + Grafana |
| **URP** | Under-Replicated Partitions，副本没在 ISR 内的分区数——**集群健康第一指标**，比 LAG 更该报警 |
| **`auto.offset.reset`** | **只在"该组没有已提交位点"时生效**（默认 `latest`）；已提交过就从提交点续，改这个参数不会让它回头重读 |

| 命令 | 干啥 |
|---|---|
| `kafka-topics.sh --describe --topic T --bootstrap-server b:9092` | 看分区数、每分区 leader、ISR / ARS |
| `kafka-topics.sh --alter --partitions N` / `--config retention.ms=…` | 扩分区（不能缩）、改 topic 级配置 |
| `kafka-consumer-groups.sh --describe --group G` | 每分区 CURRENT-OFFSET / LAG / 分配给了哪个成员 |
| `kafka-consumer-groups.sh --reset-offsets --to-earliest / --to-datetime / --shift-by --execute` | 回溯重放；**必须先停掉该组的所有消费者** |
| `kafka-metadata-quorum.sh --bootstrap-server b:9092 describe --status` | KRaft controller quorum 健康（谁当选、follower 落后多少） |
| `kafka-configs.sh --alter --entity-type brokers --entity-name 1 --add-config …` | 改 broker 级动态配置，免重启 |
| `kafka-reassign-partitions.sh` | 手工搬副本（磁盘不均 / 机器下线）；新版本支持 `--goal` 按均衡目标自动算 |
| `kcat -b $BOOT -t T -C` / `-P` | 终端里快速收 / 发（原名 kafkacat），排障比自带脚本顺手得多 |
| `kafka-features.sh --describe / --upgrade` | KRaft 特性版本开关，跨大版本升级用 |

新手最常撞的五条：

| 现象 / 报错 | 多半是这里 |
|---|---|
| 能连 bootstrap，但一直 `LEADER_NOT_AVAILABLE` / 超时 / 日志里冒出连不上的 `localhost:32xxx` | **`advertised.listeners` 配成了容器内部地址**：元数据返回的 leader 地址客户端根本回连不去。改成外部可达地址，或内外双 listener |
| "消息丢了"（消费者拉不到） | 三连查：topic `retention.ms` 是否已过期 → 组已提交位点是否早已越过（`--describe`）→ 新组 `auto.offset.reset=latest` 只读增量 |
| LAG 持续上涨 / 干脆不消费 | 先看消费者数 vs 分区数（3.3 铁律 1），再看日志有没有 rebalance 循环（5.2 第一条） |
| `NOT_ENOUGH_REPLICAS` | `acks=all` + `min.insync.replicas` 把写挡住了，先查 URP 和挂掉的 broker，而不是先降副本要求 |
| 停了几天的服务重新上线，直接跳到最新、中间全没处理 | 组停摆超过 `offsets.retention.minutes`（默认 7d）**位点被清**，重启按 `auto.offset.reset=latest` 定位。长期不消费又可能补数据的组，位点保留期要调长 |

## 七、整体总结

### 7.1 角色总表

| 角色 | 职责一句话 | 生命周期 | 崩了怎么办 |
|---|---|---|---|
| Topic / Partition | 事件的分类与分片 | 建了就在，旧段按 retention 淘汰 | 分区 leader 挂 → controller 从 ISR 选新 leader |
| Broker | 承载副本、处理读写与复制 | 7×24 有状态集群，数据在本地盘 | 单台灭不影响数据（副本在别处）；全副本灭才丢 |
| Controller（KRaft quorum） | 元数据 + leader 选举 + 副本调度 | quorum 多数存活即可用 | 少数派故障自动切主，无需人工 |
| Producer | 按 key 选分区、追加事件 | 按需进程，无状态 | 靠重试 + 幂等；`acks` / `min.insync` 决定丢不丢 |
| Consumer | 拉取、处理、推进位点 | 组内成员，可动态增减 | 触发 rebalance，未提交位点之后的消息会被重放 → 幂等兜底 |
| Consumer Group | 一份独立的消费进度 | 位点存 `__consumer_offsets`（默认保留 7 天） | 停摆超期位点被清；换组名 = 全新进度（重放的入口） |
| Group Coordinator | 编排再均衡、收位点 | 某台 broker 兼任，随分区 leader 迁移 | leader 换人后客户端刷新元数据即可 |

### 7.2 Kafka 完整工作流程

从上线到跑通一条事件流，八个动作：

1. **部署 broker 集群**：KRaft 模式下 controller quorum + N 台 broker，都是同一份二进制不同角色；数据落在各 broker 本地盘（K8s 里 StatefulSet + PVC）；
2. **建 topic，定分区数与 RF**：分区数决定并行度上界，RF 决定容灾；生产环境关掉 `auto.create.topics.enable`；
3. **生产端取元数据**：SDK 先问"各分区的 leader 在哪台 broker"，缓存路由表（`advertised.listeners` 就是这一步返回的地址）；
4. **按 key 选分区、攒批 append**：同 key 同分区 → 分区内有序；批大小与 `linger.ms` 决定吞吐；
5. **leader 落盘 + ISR 复制**：顺序追加段文件（写页缓存即可），follower `Fetch` 追平后进 ISR；
6. **满足 `acks` 契约才回 ack**：`acks=all` + `min.insync.replicas=2` = 至少两份落盘；生产端拿到 offset；
7. **消费组再均衡并分配分区**：成员 JoinGroup / SyncGroup，coordinator 保证"一个分区同组内只给一个成员"；
8. **按 offset 拉取、处理、提交位点**：Fetch 走零拷贝；处理完把新 offset 写进 `__consumer_offsets`。崩了就从上次的已提交位点重拉——**所以业务侧的幂等不是可选项，是这套语义的前提**。

### 7.3 什么时候别用它

- 只要**请求-响应**：那是 HTTP / gRPC 的活，别为了异步而绕一圈 broker；
- 队列语义重于流语义：需要单条 ACK、延迟投递、优先级队列、按内容路由 → RabbitMQ / NATS JetStream / 云厂商 SQS 更贴；
- 只有 1 个下游、不需要重放、QPS 很低：一张任务表 + 定时任务更省，Kafka 是**有状态集群，要人养**（分区、ISR、容量、保留策略、磁盘 IO）；
- 需要"多步骤流程保证跑完"的状态机 → [[Temporal]]；Kafka 只负责把事件送到，不管你有没有做完；
- 轻量共享状态 / 短队列 → [[Redis]] 的 list / stream 够用了（但重放能力、吞吐、生态不在一个量级）。

### 7.4 生态与选型边界

| 方案 | 定位 |
|---|---|
| **Apache Kafka** | 事实标准；KRaft 去掉 ZK 依赖，分层存储与 Share Groups / Queues（KIP-559）正在补"队列"能力 |
| **Redpanda** | C++ 重写、无 JVM 无 ZK，协议兼容；单二进制运维取向 |
| **AutoMQ** | 存算分离，把分区日志放对象存储（S3/OSS），弹性与成本优势明显 |
| **Pulsar** | 计算存储分离 + 原生多租户，流与队列都做，Broker/BookKeeper 两套组件 |
| **RabbitMQ / NATS** | 任务分发语义（每消息确认、路由、延迟），不是可重放日志 |
| 周边 | **Kafka Connect**（与 DB / 对象存储的现成管道）、**ksqlDB / Flink / Kafka Streams**（流处理）、**Burrow / Cruise Control / kafka-exporter**（LAG 与再均衡观测、副本自动均衡） |

**一句话**：Kafka 把"某件事发生了"做成一份所有下游都能独立读取、可回溯的公共账本；你交出**分区内才有序 + 消费必须幂等 + 有状态集群要养**这三条纪律，换回生产端与全部下游的彻底解耦。

## 相关

- 上游：[[平台组件]]（MOC）
- 项目用法：[[Kafka项目实战]]（审计日志异步传送带：apiserver 产、独立进程消费落 PG）
- 流程编排对照：[[Temporal]]（控制流 vs 数据流；常见组合是 Kafka 进、Temporal 编排）
- 轻量替代对照：[[Redis]]（list / stream 与 pubsub 的能力边界、复制一致性语义差异）
- 交付与部署：[[Helm&Kustomize]]（bitnami chart）· [[GitOps 与 FluxCD]]（Strimzi CR 的 GitOps 交付）
- 可观测配合：[[SigNoz]]（消费端 trace 与 LAG 指标）· [[KPS 与 Keep]]（URP / LAG 告警）
- 官方文档：[Kafka](https://kafka.apache.org/documentation/) · [KRaft 迁移](https://kafka.apache.org/40/overview/) · [franz-go](https://github.com/twmb/franz-go) · [kcat](https://github.com/edenhill/kcat) · [Strimzi](https://strimzi.io/)
