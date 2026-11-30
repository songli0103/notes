---
tags:
  - 平台组件
  - temporal
  - 工作流引擎
  - 分布式
  - 教学
created: 2026-11-29
---

# 🍜 Temporal

> 故事线：手写多步骤跨服务流程的病 → Temporal 的解 → 搭最小工程骨架先跑起来 → 回头讲五个角色分别站在哪一层、一台 Worker 的内部构造，以及整条链路怎么接力 → Worker 半夜崩了如何靠 Event History 重放续跑 → 命令速查与总结。示例统一用 **Go SDK**，工程里有履约 / 取消 / 对账三条流程，重点跟完履约那条。

## 一、为什么要引入

### 1.1 手写多步骤流程的五种病

场景：一次业务操作要依次调多个下游服务，一步成功才能进下一步。不用 Temporal 就只能手写胶水代码，而胶水永远围着这几个病转：

| 痛点 | 具体场景 |
|---|---|
| 进程随时会挂 | 扣款成功、扣库存时崩了——钱扣了库存却没动，流程断在半路 |
| 调用失败没人管 | 下游超时或正在发版（5 分钟后本来能成功），但不会再有人试 |
| 重复执行 | 两个实例同时抢到同一笔业务，扣款扣两遍 |
| 走不下去要补偿 | 后面某步彻底失败得回滚前面的扣款，而退款自己也会失败 |
| 改一步动全身 | 业务加一步，状态枚举、扫描 job、补偿链全跟着改，改漏一处就是资损 |

真正的业务逻辑只有 30 行，其余 500 行全是"保证它能跑完"的胶水——而且这套轮子和业务无关，每个后端团队都在重复造。

### 1.2 Temporal 的解：把"跑到完成"交给平台

它给这类问题起的名字是 **Durable Execution（持久化执行）**：**代码描述流程该怎么走，Server 的 Event History 记录实际走到哪**。你只写业务步骤和补偿，"一定跑完"由平台保证。

| 手写的病 | Temporal 的解 |
|---|---|
| 状态表 + 按 status 断点续跑 | 进度由 Server 的 Event History 记账，崩了靠重放接着跑；卡在哪一步 Web UI / CLI 直接看 |
| 重试表 + cron 扫描 | 失败调用由平台按 `RetryPolicy` 自动退避重试 |
| 幂等键 + 分布式锁抢单 | Workflow ID 唯一即天然互斥（同 ID 有运行中实例时二次启动直接报错） |
| 补偿逻辑链 | `Refund` 就是 Workflow 里普普通通的一步 |
| 改流程牵一发动全身 | 加一步减一步，改的就是 Workflow 函数本身 |

写惯 K8s Operator 的人可以一句话定性：**Temporal 做的事就是把"对一个对象反复 reconcile 直到完成"做成通用平台，只不过把 `status` 换成了 Event History。**

## 二、最小工程骨架：先跑起来

整个使用面只有四类文件——多个 Workflow 函数、多个 Activity 函数、worker 入口、starter 入口：

```
fulfill-service/
├── workflows/
│   ├── fulfill.go          # FulfillWorkflow：扣款 → 扣库存 → 发货
│   ├── cancel.go           # CancelWorkflow：退款 → 通知
│   └── settle.go           # SettleWorkflow：对账 → 打款（cron 每日）
├── activities/steps.go     # Charge / DeductStock / Ship / Refund / Reconcile / Payout
├── worker/main.go          # 常驻进程：一张注册表，poll fulfill-queue
└── starter/main.go         # 业务入口（下单 API / 取消 API / cron）
```

**① 起 Server**——单机 dev 模式，内存或 SQLite 存储，自带 Web UI：

```bash
temporal server start-dev    # gRPC :7233，Web UI http://localhost:8233
```

**② workflows/fulfill.go**——一条流程就是一个普通函数，只写"分几步、失败了怎么补"：

```go
func FulfillWorkflow(ctx workflow.Context, req FulfillReq) (string, error) {
    // 这一步之后所有 Activity 共用的超时与重试策略
    actCtx := workflow.WithActivityOptions(ctx, workflow.ActivityOptions{
        StartToCloseTimeout: time.Minute,
        RetryPolicy:         &temporal.RetryPolicy{MaximumAttempts: 5},
    })

    var r ChargeResult
    if err := workflow.ExecuteActivity(actCtx, Charge, req).Get(ctx, &r); err != nil {
        return "", err // 重试 5 次仍失败才走到这里
    }

    if err := workflow.ExecuteActivity(actCtx, DeductStock, req).Get(ctx, nil); err != nil {
        workflow.ExecuteActivity(actCtx, Refund, req).Get(ctx, nil) // 补偿也是普通一步
        return "", err
    }

    var d ShipResult
    if err := workflow.ExecuteActivity(actCtx, Ship, req).Get(ctx, &d); err != nil {
        return "", err
    }

    // Temporal 的 Timer：等 25 分钟不占线程，进程重启照样响
    workflow.Sleep(ctx, 25*time.Minute)
    return "done: " + d.TrackingNo, nil
}
```

`cancel.go`、`settle.go` 是同样写法的另外两个函数，不必再看一遍。

**③ activities/steps.go**——真正碰外部世界的地方：

```go
func Charge(ctx context.Context, req FulfillReq) (ChargeResult, error) {
    resp, err := paymentClient.Charge(ctx, req.OrderID, req.Amount) // HTTP / DB / MQ 全写在这
    if err != nil {
        return ChargeResult{}, err // 只管返回 error，重试交给 Temporal
    }
    return ChargeResult{TxID: resp.TxID}, nil
}
```

**④ worker/main.go**——一个进程、一个队列、一张注册表（把上面那些函数交给 Worker）：

```go
func main() {
    c, _ := client.Dial(client.Options{HostPort: "localhost:7233"})

    // 三条流程共用同一个队列，活动也只注册一份
    w := worker.New(c, "fulfill-queue", worker.Options{})
    w.RegisterWorkflow(workflows.FulfillWorkflow)
    w.RegisterWorkflow(workflows.CancelWorkflow)
    w.RegisterWorkflow(workflows.SettleWorkflow)
    w.RegisterActivity(activities.Charge)
    w.RegisterActivity(activities.DeductStock)
    w.RegisterActivity(activities.Ship)
    w.RegisterActivity(activities.Refund)    // 履约失败补偿、用户退款都用它
    w.RegisterActivity(activities.Reconcile)
    w.RegisterActivity(activities.Payout)

    w.Run(worker.InterruptCh()) // 阻塞常驻，Ctrl+C 优雅退出
}
```

**⑤ starter/main.go**——它就是"客户端"，我们自己的业务代码，职责只有一件事：告诉 Server 发起哪条流程。

```go
func main() {
    // 1) 连 Server——地址和 namespace 要和 worker 那侧一致
    c, err := client.Dial(client.Options{HostPort: "localhost:7233", Namespace: "default"})
    if err != nil { log.Fatal(err) }
    defer c.Close()

    ctx := context.Background()

    // 2) 发起一条履约流程：四个要素——流程 ID、队列名、Workflow 函数、入参
    run, err := c.ExecuteWorkflow(ctx, client.StartWorkflowOptions{
        ID:        "fulfill-20261129-001", // 同一时刻只能有一个 running 的同 ID 执行
        TaskQueue: "fulfill-queue",        // 必须等于 worker.New 里的队列名
    }, workflows.FulfillWorkflow, req)     // 函数本身 + 传给它的入参
    if err != nil { log.Fatal(err) }

    // 3) 要不要等结果？ExecuteWorkflow 是异步的，不等也能往下走
    var result string
    if err := run.Get(ctx, &result); err != nil {
        log.Fatal(err) // 重试耗尽、被取消都落到这里
    }
    fmt.Println(result) // done: SF13912345678
}
```

**⑥ 跑通**：`go run ./worker` 常驻 → `go run ./starter` 发起履约流程 → Web UI 里选 `fulfill-queue` 能看到这条执行；打开 `fulfill-20261129-001`，History 会随每一步逐步增长。

## 三、五个角色站在哪一层

### 3.1 谁记账、谁决定、谁动手

跑起来的东西只有五个，把边界一次划清：

| 角色 | 技术上是什么 | 跑在哪 | 职责边界 |
|---|---|---|---|
| **Temporal Server** | 一套集群服务 + 外接数据库（内部四个服务，拆解见 3.4） | 平台层（你自己集群里的有状态服务） | **只记账和调度**：写 Event History、决定何时派哪个 task、按策略重试、提供查询入口；**从不执行你的函数** |
| **Worker 进程** | 你写的普通 Go 进程，`w.Run()` 后常驻 | 业务侧，K8s 里就是个多副本 Deployment | 唯一执行代码的地方：持一张注册表（N 个 Workflow 类型 + M 个 Activity 类型），主动 poll 队列领 task |
| **Workflow 函数** | 一个特殊签名的 Go 函数（收 `workflow.Context`） | Worker 进程内，Workflow 那条回路（见 3.2） | **只决定下一步做什么**：算分支、请求调 Activity、设 Timer；不许碰网络 / DB / 文件 |
| **Activity 函数** | 一个普通 Go 函数（收 `context.Context`） | Worker 进程内，Activity 那条回路（见 3.2） | **真的动手**：HTTP、DB、MQ 全在这里；失败由 Server 按 `RetryPolicy` 重派 |
| **Task Queue** | Server 侧的一个逻辑名字（无需创建） | 存在 Server 的记录里 | 面向你的主要是两种 task：`WorkflowTask`（请 Worker 算下一步）、`ActivityTask`（请 Worker 做一次外部调用） |

一次执行的分工就四句话：

1. 客户端调 `ExecuteWorkflow` → Server 建一条 Execution，并把一个 **WorkflowTask** 排进指定队列；
2. 某个 Worker 副本领走它，跑你的 Workflow 函数，得到一个**决定**："该调 Charge 了"——自己不动手；
3. Server 把决定记成 `ActivityScheduled`，再把一个 **ActivityTask** 排进队列；Worker 领走它，真去调支付接口，把 `tx-123` 回报；
4. Server 记下结果，再排一个 **WorkflowTask** 让流程往下算——如此循环到 `return`。

```mermaid
flowchart LR
    CL["客户端<br/>下单 / 取消 / cron"]
    SV["Temporal Server<br/>记账 + 调度"]
    Q["Task Queue<br/>fulfill-queue"]
    DS["下游服务<br/>支付 / 库存 / 物流"]
    subgraph WK["Worker 进程（唯一执行代码的地方）"]
      direction TB
      WF["Workflow 代码<br/>算下一步 → 请求调 Activity"]
      AC["Activity 代码<br/>真调下游接口"]
    end
    CL -->|"① ExecuteWorkflow"| SV
    SV --- Q
    SV -->|"② WorkflowTask"| WF
    WF -->|"③ 决定: 该调 Charge"| SV
    SV -->|"④ ActivityTask"| AC
    AC -->|"⑤ HTTP 扣款"| DS
    AC -->|"⑥ 回报 tx-123"| SV
    SV -->|"⑦ 再来一个 WorkflowTask"| WF
```

图里 Server→Worker 的箭头是逻辑视图，实际方向都是 Worker 长轮询去领——Server 从不外连 Worker。

### 3.2 一台 Worker 内部：两条回路，N 个副本

`worker.New(c, queue, opts)` 是一个对象，`Run()` 起来是一个进程，但这个进程内部是**两套并行回路**：

| 回路 | poll 什么 task | 跑什么代码 | 单次耗时 | 主要限流参数 |
|---|---|---|---|---|
| Workflow 回路 | WorkflowTask（请它算下一步） | Workflow 函数，产出"下一步做什么" | 毫秒级，必须快 | `MaxConcurrentWorkflowTaskExecutionSize` / `MaxConcurrentWorkflowTaskPollers` |
| Activity 回路 | ActivityTask（请它做一次外部调用） | Activity 函数，真调下游 | 秒级到分钟级 | `MaxConcurrentActivityExecutionSize` / `MaxConcurrentActivityTaskPollers` |

Workflow 回路"必须快"是有硬指标的：**WorkflowTask 默认超时 10 秒**（`StartWorkflowOptions.WorkflowTaskTimeout`）。函数里一旦有阻塞调用，超时后 Server 就反复重派并报 `deadline exceeded`——第五章那条报错就是这么来的。Activity 回路没有这个限制，慢的是下游，不是你的编排逻辑。

所以一个进程里同时跑着你的 Workflow 代码和 Activity 代码。把同一份二进制起 N 个（K8s 里 N 个 Pod）就是 **N 个副本**：每个副本内部都有这两条回路，它们一起 poll 同一个队列、把活分摊掉。注意这不等于重复执行：**一个 task 只被恰好一个副本领走**，poll 到就从队列摘除；多副本换来的是吞吐 ×N 和容灾。

### 3.3 三个粒度：客户端调什么、Worker 装什么、队列怎么分

**调用粒度——客户端只能碰 Workflow。**

| 客户端能做的事 | API |
|---|---|
| 发起新流程（类型 + 入参 + 队列 + ID） | `ExecuteWorkflow` |
| 向运行中的实例送消息 / 问进度 | `SignalWorkflow` / `QueryWorkflow` / `SignalWithStartWorkflow` |
| 叫停 / 强杀 / 回退重跑 | `CancelWorkflow` / `TerminateWorkflow`；回退重跑用 CLI `workflow reset`（SDK 侧是 `ResetWorkflowExecution`） |
| 查状态、列清单、看 History | `DescribeWorkflowExecution` / `ListWorkflow` / `GetWorkflowHistory`（CLI 对应 `workflow describe` / `list` / `show`） |
| 定时流程 | `StartWorkflowOptions.CronSchedule`（新版本平台推荐用 Schedules 取代 cron） |

反过来，**没有任何 API 能从外部直接调一个 Activity**——它只被所属的那次 Workflow 执行调度。真要单独触发，只能包一层只含这个 Activity 的 Workflow。

**注册粒度——一个 Worker 想装多少类型都行，这就是常态。**

注册表就是一张"类型名 → 函数"的映射：同一个 `worker.New(...)` 实例上 `RegisterWorkflow` / `RegisterActivity` 调多少次都行，注册了什么才能执行什么；一个进程也能 `worker.New` 多个实例分别监听不同队列。反过来说，注册表里没有的类型，任务派下来也领不了：报 `unable to find workflow type` / `activity type not registered`。

**队列怎么分——一个队列默认够用，两种信号出现才拆。**

一次执行默认只待在一个队列里（`ExecuteWorkflow` 指定的那个），但每个 Activity 可以用 `ActivityOptions.TaskQueue` 改投别的队列，于是同一条流程能横跨几个队列。该拆的信号：一类活要独立扩容（CPU 密集或长跑的 Activity 混在通用池里会拖慢所有人），一类活要独立限流或权限隔离（能碰生产库的 Worker 不该和只调公开 API 的 Worker 同池）。拆完记得每类队列都要有副本在 poll，否则任务只会躺在没人领的队列里卡在 `Scheduled`。

### 3.4 部署视角：这些角色怎么接力

先把前面那些角色摊成一张静态拓扑图——第三章讲的是"谁负责什么"，这张图讲"谁跑在哪、谁连谁"（Server 只画到"入口 + 后端 + 数据库"三层，内部四个服务的分工见下表）：

```mermaid
flowchart TB
    subgraph CLIENT["使用方（都是客户端）"]
        direction LR
        CL["业务代码里的 SDK Client<br/>Start / Signal / Query"]
        OPS["CLI / Web UI<br/>排错、看 History、手工完结"]
    end
    subgraph SVC["Temporal Service（平台层，你运维）"]
        direction TB
        FE["Frontend Service<br/>唯一入口 7233"]
        BK["History / Matching / Worker<br/>记账、匹配 task、内部杂活"]
        DB[("数据库<br/>存 Event History，事实源")]
    end
    subgraph WK["Worker 进程（业务侧，多副本 Deployment）"]
        direction TB
        WFW["Workflow 回路"]
        WAC["Activity 回路"]
    end
    DS["下游服务<br/>支付 / 库存 / 物流"]

    CL -->|"gRPC 7233"| FE
    OPS --> FE
    WFW -->|"long poll 领 WorkflowTask"| FE
    WAC -->|"long poll 领 ActivityTask"| FE
    FE --> BK
    BK --> DB
    WAC -->|"真正的业务调用"| DS
```

Server 那格展开的四个服务，各有独立的扩容曲线：

| 组件 | 干什么 | 默认端口（可配） |
|---|---|---|
| **Frontend Service** | 无状态网关，所有进出的唯一入口：鉴权、限流、校验，再按 Workflow ID 哈希路由到后端 | gRPC 7233（客户端和 Worker 都连这一个）· 成员发现 6933 |
| **History Service** | 真正记账的：每条执行归属一个 History Shard，写 Event History、维护可变状态与内部队列（transfer / timer / visibility） | 7234 · 6934 |
| **Matching Service** | 托管你看到的 Task Queue，负责把 task 和正在 poll 的 Worker 配对 | 7235 · 6935 |
| **Worker Service** | 跑 **Temporal 自己的**系统流程：历史归档、过期清理、跨集群复制 | 6939（成员发现）；它发起的内部流程同样走 Frontend 入口 |

图里省掉的一块：Elasticsearch（或 SQL 高级可见性）只服务 `List` 类查询，是可选件，不参与执行链路。

三个容易踩的点：

- **Worker Service ≠ 你的 Worker**，只是撞名：前者是平台自己的后台杂役（归档、清理、复制），跑在 Server 侧；后者是你写的业务进程——整张图里只有 Worker 进程那一格跑的是你的代码。
- **入口只有 Frontend**：SDK Client、CLI、Web UI、Worker 的 long poll，四条线全打到 7233，没有任何一方直连 History / Matching。
- **`temporal server start-dev` 是这一整坨的懒人包**：四个服务 + Web UI 塞进一个进程、后端挂 SQLite——第一章那条命令起的"一个二进制"就是上面这张图。生产环境按 Helm chart 拆成四个 Deployment 各横向扩，数据库换成独立部署的 MySQL / PostgreSQL / Cassandra，Event History 全在数据库里，Server 进程本身可随便重启。

拓扑之外，上线阶段你只做两件事：部署好 Server，再把上面那些函数打成一个常驻进程、多副本部署。之后每个业务动作都只是客户端点火——整条接力画成时序图（注意所有"派活"箭头的发起方都是 Worker，long poll 领活，Server 从不外推）：

```mermaid
sequenceDiagram
    participant CL as 客户端<br/>API / cron
    participant SV as Temporal Server<br/>+ 数据库
    participant WK as Worker 副本 ×N<br/>内含两条回路
    participant DS as 下游服务

    Note over CL,DS: 上线阶段（一次性）
    Note over SV: 运维一次性准备：部署 Server + 接数据库 + 建 namespace
    Note over WK: 打镜像、起 Deployment 多副本<br/>注册表：Fulfill/Cancel/Settle + Charge/Refund/…
    WK->>SV: long poll：队列有活吗?（挂住等）

    Note over CL,DS: 运行阶段（每条流程）
    CL->>SV: ExecuteWorkflow(类型, 入参, 队列, ID)
    SV-->>CL: 立刻返回 Run 句柄（异步，不等结果）
    SV->>SV: 记 WorkflowStarted，把一个 WorkflowTask 入队
    loop 每个 Activity 转一轮，共 N 轮
        WK->>SV: long poll 领走 WorkflowTask（有并发空位才领）
        WK->>WK: 跑 Workflow 代码 → 只回报决定，不碰外部
        SV->>SV: 记 ActivityScheduled，ActivityTask 入队
        WK->>SV: long poll 领走 ActivityTask（可能是另一副本）
        WK->>DS: 真调 HTTP / DB
        DS-->>WK: tx-123
        WK->>SV: TaskCompleted
        SV->>SV: 记 ActivityCompleted → 再派下一个 WorkflowTask
    end
    WK->>SV: 最后一轮：函数 return "done"
    SV->>SV: 记 WorkflowCompleted
    CL->>SV: （全程随时）Signal / Query / Describe 追问进度
```

一句话：**Server 是记账的中间人，Worker 主动领活，客户端只管点火和追问。**

## 四、凌晨三点 Worker 崩了，靠重放断点续跑

上面都是顺利路径。这一章看它最值钱的地方：进程没了，流程还能自己接着跑。

### 4.1 崩了之后发生了什么

场景：`FulfillWorkflow` 跑到一半——扣款 ✅、扣库存 ✅、发货的 ActivityTask 刚被副本 B（多副本里的某一个 Worker 进程）领走，正在调下游物流 HTTP，**这个 Pod 被 OOM 杀了**。没有 Temporal 的话，这条执行会永远卡在"已扣库存"，只能靠状态表 + 扫描 job + 人工排查。

两个关键点：

**① Activity 挂了 → 换人重做。** Server 等到超时就把这次执行判为失败并按策略重排 ActivityTask，所以**副本 B 崩掉的那次发货会被重跑**。（等的是你配的 `StartToCloseTimeout`，骨架里是 1 分钟——超时之后 Server 才把这次尝试判失败，不是秒级发现）认准这条语义：**Activity 是 at-least-once**——副本领走任务、调完下游、回报之前崩掉，Server 收不到回复就会重排，同一个 Activity 因此可能跑好几遍。**接口幂等仍是你自己的事**（带唯一请求 ID，由下游查重）：Temporal 只把重试变成默认动作，不替你防重复扣款。

**② Workflow 状态没了 → 重放重建。** "进行到哪一步、Charge 返回了什么、本地变量 `r.TxID` 是多少"全在内存里，进程崩了就没了。但 History 里躺着 `WorkflowStarted → Charge Scheduled → Charge Completed(结果) → DeductStock Scheduled → DeductStock Completed(结果)……` 整本流水账。新副本领到 WorkflowTask 后**从函数第一行重新执行**，每一步向 History 要答案：已完成的 Activity 直接返回记录值，已过的 Timer 直接算作已响，函数回到崩溃前的位置接着走。

**断点续跑不是保存了现场快照，而是让现场可以从流水账里逐步推导出来。**

### 4.2 重放的前提：确定性

既然靠"重跑一遍"恢复，重跑的每个分支决策就必须和第一次完全一致，否则 History 对不上，报 `non-deterministic` 错误。几条铁律：

| 铁律 | 原因 | 正确姿势 |
|---|---|---|
| 不能用 `time.Now()` | 两次执行拿到不同值 | `workflow.Now(ctx)` |
| 不能用 `math/rand` | 同上 | `workflow.SideEffect`，或让 Activity 算好当结果返回 |
| 不能调网络、读写文件、起裸 goroutine | 这些不受 History 约束，会把函数推进到别的分支 | 副作用放进 Activity；并发用 `workflow.Go` |
| 不能有无限循环 | 重放时它永不收尾，History 也会一直涨（单条执行有事件数上限，默认约 5 万条，超了就必须切分） | 改成由 Signal / Timer 驱动的等待；长流程用 `Continue-As-New` 续一条新的 |
| 改 Workflow 代码要给旧实例留后路 | 老实例重放旧代码、新实例重放新代码，History 必须两边都对得上 | 版本补丁 `GetVersion` / `Patch`；Activity 兼容性先行 |

## 五、命令速查与新手报错

先钉三个反复出现的名词：

| 名词 | 一句话 |
|---|---|
| **Namespace** | Server 内部的隔离域，配额、保留策略、权限都挂在它上面；CLI 用 `-n` 指定，默认 `default` |
| **Execution / Run ID** | 一个 Workflow ID 是一条逻辑流程；每次真正启动产生一个 Run ID，`Continue-As-New` 会换新的 Run ID（老的可追溯） |
| **Event History** | 这条执行的事件流水账，Server 侧的唯一事实源；重放、审计、排错都读它 |

| 命令 | 干啥 |
|---|---|
| `temporal server start-dev` | 本地 dev 服务（见第二章），gRPC :7233 / Web UI :8233 |
| [Helm chart](https://github.com/temporalio/helm-charts) / `temporalio/auto-setup` 镜像 | 生产部署，后端外接 MySQL / PostgreSQL / Cassandra |
| `temporal workflow show --workflow-id <id>` | 看这条流程的 History 流水账，排错第一入口 |
| `temporal workflow describe --workflow-id <id>` | 当前状态、卡在哪一步、重试次数 |
| `temporal workflow signal / query / cancel / terminate` | 发信号、问进度、叫停 |
| `temporal task-queue describe --task-queue <name>` | 看队列上有没有 poller——排查"没人领活" |
| `temporal activity complete --workflow-id … --run-id … --activity-id …` | 配合 Async Completion 手工完结人工审批类 Activity |
| `temporal workflow reset --workflow-id <id> --reason "…" --type LastWorkflowTask` | 回退到某个历史点重跑；`--type` 可选 FirstWorkflowTask / LastWorkflowTask / LastContinuedAsNew / BuildId，也可用 `--event-id` 精确定位 |

新手最常撞的三条：

| 现象 / 报错 | 多半是这里 |
|---|---|
| 流程长时间停在 `Scheduled`，History 不涨 | 没副本在领活：worker 没起、队列名两边不一致、类型没注册（见 3.3）；`temporal task-queue describe` 看 pollers 空不空 |
| `non-deterministic error` | 改了 Workflow 代码没走 `GetVersion`，在跑的旧实例重放对不上账 |
| WorkflowTask `deadline exceeded` | Workflow 代码里做了阻塞调用（调网络、`time.Sleep`、裸 goroutine），违反 4.2 的铁律 |

## 六、整体总结

| 角色 | 职责一句话 | 生命周期 | 碰外部？ | 崩了怎么办 |
|---|---|---|---|---|
| Temporal Server | 记账 + 调度 | 7×24 集群，数据在数据库 | ❌ | 自身高可用 |
| Worker 进程 | 唯一执行代码的进程 | 常驻，多副本；内含两条回路 | ✅ 跑 Activity 时碰外部；跑 Workflow 代码时不碰 | 重启继续 poll，它领的 task 超时后重派 |
| Workflow 函数 | 编排：只决定下一步 | 一个业务实例一条执行，可跑数天 | ❌（铁律） | 靠 History 重放断点续跑 |
| Activity 函数 | 执行：真调外部 | 按 ActivityTask 生命周期，at-least-once | ✅ | 换副本重做，接口必须幂等 |
| Task Queue | 逻辑队列名 | 只是个名字，无需创建 | ❌ | 不是独立服务、无需运维；积压的 task 同样持久化在数据库里，Worker 全挂了活也不丢 |

**Temporal 完整工作流程**——从上线到跑完一条流程，八个动作（箭头方向都以 Worker 主动领活为前提，拓扑见 3.4 架构图、接力见 3.4 时序图）：

1. **部署 Temporal Server**：现成的集群服务，不用自己写；后端接一个数据库，用来存 Event History；
2. **写 Workflow + Activity 代码**：都是普通 Go 函数，一个只决定下一步，一个真去调外部；
3. **打成镜像，部署成 Worker**：常驻进程，K8s 里就是一个 Deployment 起多个副本；Worker 只出站连 Server，不对外开端口；
4. **Worker 启动后主动轮询 Task Queue**：long poll 问 Server"这个队列有活吗"，挂住等，等 Server 分配 task；
5. **客户端（API 服务）调 `ExecuteWorkflow()`**：告诉 Server"启动这条 Workflow，入参是这些，投到哪个队列"——异步返回 Run 句柄，不等流程跑完；
6. **Server 把 task 放进 Task Queue**：第一轮放进去的是 **WorkflowTask**；队列里只有"哪条执行的下一步该跑哪个类型 + 入参"，**不传你的代码**；
7. **空闲的 Worker 轮询到 task，领走执行**：Workflow 回路跑函数，只回报"该调 Charge 了"；Server 记下 `ActivityScheduled`、再排一个 **ActivityTask**，副本领走它才真的去调下游接口；
8. **执行完汇报给 Server，Server 更新 Event History，推进下一步**：写 `ActivityCompleted`（含返回值），再排一个 WorkflowTask——注意**"推进"是 Worker 把函数从头重放一遍**（已完成步骤直接从 History 取返回值，不重调接口），如此循环到 `return`，History 落 `WorkflowCompleted`。

**什么时候别用它**：要求毫秒级同步返回的调用链（每次推进都要过一趟记账）、只有一步且不需要重试补偿的逻辑（一个函数加重试中间件就够）、以及团队还没准备好接受"编排代码必须确定性 + Activity 必须幂等"这两条纪律的时候——纪律不落地，Temporal 只是把复杂度挪了个地方。

**一句话**：Temporal 把"保证代码跑到完成"从每个业务里抽出来做成平台；你交出"编排与执行分离 + 确定性铁律 + Activity 幂等"三条纪律，换回那一叠胶水代码彻底消失。

## 相关

- 上游：[[平台组件]]（MOC）
- 消息传送带对照：[[Kafka]]（异步事件流 vs 有状态流程编排，解决的是不同层的问题）
- 告警自动化对照：[[KPS 与 Keep]]（Keep 的告警工作流同样是多步骤编排场景，可对比实现思路）
- 官方文档：[Temporal](https://docs.temporal.io/) · [Go SDK](https://pkg.go.dev/go.temporal.io/sdk) · [GitHub](https://github.com/temporalio/temporal)
