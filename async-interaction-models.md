### 实时响应不等于异步执行: 从 Micro-turn 到 Fork

**当时的场景:** 在研究 TML 的 Interaction Models 和 Inkling Interaction 时, 我最初比较关注全双工交互及前后台双 Loop 架构, 甚至准备基于两个不同的模型实现这个系统. 但后来意识到, 双 Loop 的目的实际上是实现异步任务执行, 而新版 Inkling 引入的 Fork-based Parallel Decoding 可能是一种更本质的实现机制.

#### Micro-turn 解决的是响应性, 而不是任务并发

Micro-turn 通过在 Decode 之间穿插新输入的 Incremental Prefill, 使模型不必等到整个回复结束才能感知外部变化.

但及时响应并不意味着任务能够持续推进.

想象一个 Skydive 的使用场景: 用户一边观察屏幕, 一边不断说话, 补充指令. 如果模型始终优先响应用户的新输入, 就可能陷入不断说"好的", "是的", "接下来我将..."的状态, 却没有足够机会真正执行任务.

这不是对 Skydive 实际行为的描述, 而是一个用于理解调度问题的假想场景.

Micro-turn 类似于一个能够被频繁抢占的单线程程序. 即使新事件能够得到及时处理, 原有任务仍然可能因为缺乏计算预算而陷入 Starvation (饥饿).

#### 从双 Loop 到 Fork-based Execution

TML 早期的解决方案是将实时交互和耗时任务交给两个独立运行的模型.

```mermaid
flowchart LR
    U[Human] <--> I[Interaction Model]
    I -->|Delegate| B[Background Model]
    B -->|Result| I
    B <--> T[Tools]
```

新版 Inkling 则允许 Interaction Model 在任意 Micro-turn 创建独立的推理分支. 每个分支可以自行推理, 调用工具, 也可以依需要启动一个更强的后台模型.

```mermaid
flowchart TD
    U[Human] <--> M[Main Stream]
    M -->|Fork| A[Reasoning Branch]
    M -->|Fork| B[Tool Calling Branch]
    M -->|Fork| C[Delegation Branch]
    C <--> D[Optional Backend Model]
    A -. Result .-> M
    B -. Result .-> M
    C -. Result .-> M
```

Fork 不仅使任务执行本身异步化, 甚至可以让生成工具调用参数和任务描述的 Decode 过程也独立于主推理流.

因此, Background Model 不再是实现异步执行的必要组件, 而成为扩展系统推理能力的可选组件. TML 新版文章也明确区分了 Standalone 和 Backend 两种模式.

#### 与异步编程的联系

Fork-based Interaction Model 更像计算机程序中的异步编程或协程机制.

| 异步编程 | Interaction Model |
|---|---|
| Event Loop | Main Interaction Stream |
| Event | 新的音视频输入 |
| Coroutine / Task | Forked Inference Session |
| Coroutine State | 独立的推理状态和 KV 后缀 |
| Future | 尚未完成的后台任务 |
| Completion Event | 异步结果回注 |

主推理流可以持续处理用户输入, 而各个分支能够独立推进任务. 新版 Inkling 通过引用共享已有 Radix Tree 的前缀, 避免分叉时重新 Prefill 整段历史.

不过, 这里的协程是一个帮助理解的类比, 而不是说其底层一定使用了某种语言的 Coroutine 实现. Fork 提供逻辑上的并发能力, 不自动保证 GPU 上的物理并行或者任务进度. Runtime 仍然需要合理调度计算资源, 同时保障实时响应和各分支的持续推进.

#### 最终形成的心智模型

一个始终响应用户但无法完成工作的 Agent, 和一个一直忙于计算而导致 UI 卡死的程序, 本质上面临的是同一类调度问题.

- Micro-turn 解决 Responsiveness.
- Fork-based Execution 提供 Concurrency, 使任务能够独立推进.
- Scheduling 负责在响应性和任务进度之间分配资源.

相比固定的双 Loop 架构, 更值得关注的是三个基础推理原语: Incremental Prefill, Context Fork 和 Async Result Injection.

双 Loop 只是这些原语的一种应用形式.

从这个角度看, Interaction Model 的演进不仅是让模型能够实时感知和回应, 也是在尝试建立一种原生支持异步编程语义的模型推理架构.

**参考资料:**

- [Interaction Models: A Scalable Approach to Human-AI Collaboration](https://thinkingmachines.ai/blog/interaction-models/), 2026-05-11.
- [Introducing Inkling Interaction](https://thinkingmachines.ai/news/inkling-interaction/), 2026-12-17.
