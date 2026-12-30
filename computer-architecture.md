### SMT 的本质: 前端分时复用与后端同时发射

**当时的场景:** 在阅读 Hennessy 和 Patterson 的 *Computer Architecture: A Quantitative Approach* 时, 我对 SMT 的理解是, 流水线前端通常每拍处理来自同一个线程的指令, 但发射端可以在同一拍发射来自不同线程的指令. 结合书中 Figure 3.31 对几种多线程架构的比较, 我们进一步明确了这种机制, 以及教材和现代微架构讨论中 Issue 一词的语义差异.

SMT (Simultaneous Multithreading) 的典型实现方式是前端分时服务不同线程, 而后端允许多个线程同时使用执行资源.

![前端分时供给, 后端同时发射](assets/smt-frontend-backend.svg)

不过, 前端每拍只能服务一个线程并不是 SMT 的定义约束, 而是典型微架构的实现策略. 理解 SMT 的关键在于区分前端线程选择和后端指令调度.

#### 四种架构的本质区别

根据 Hennessy 和 Patterson 的 Figure 3.31, 可以从执行资源的利用情况来理解 Superscalar, Coarse-grained MT, Fine-grained MT 和 SMT 之间的区别.

![四种架构的执行槽位利用情况](assets/smt-execution-slots.svg)

*根据 AQA Figure 3.31 重新绘制的教学示意图.*

图中每一行代表一个 clock cycle, 每一列代表一个 execution slot. 不同颜色代表不同的硬件线程, 空白代表未被利用的执行资源.

这里存在两种资源浪费:

- **Vertical waste:** 某些周期完全没有指令可以执行, 例如 cache miss 导致的长时间停顿.
- **Horizontal waste:** 某个周期有指令可以执行, 但是指令级并行性 (ILP) 不足, 无法填满所有执行槽位.

| 架构 | 线程调度策略 | 减少 Vertical waste | 利用 TLP 减少 Horizontal waste |
|---|---|---|---|
| Superscalar | 单线程 | — | 否 |
| Coarse MT | 遇到长延迟事件时切换线程 | 部分 | 否 |
| Fine MT | 每拍选择一个线程 | 是 | 否 |
| SMT | 同一拍允许多个线程使用执行资源 | 是 | 是 |

Fine-grained MT 通过在不同周期选择不同线程来减少空闲周期. 但如果被选中的线程在当前周期只有两条就绪指令, 那么一个 4-wide 处理器仍然可能浪费两个执行槽位.

SMT 则允许用其他线程的就绪指令填补这两个槽位.

**SMT 最关键的贡献就是利用线程级并行性 (TLP) 来弥补单个线程的指令级并行性 (ILP) 不足.**

#### Issue 的语义差异与流水线中的解耦

教材的图注中有一句特别值得注意:

> In all existing SMTs, instructions issue from only one thread at a time.

紧接着, 教材指出后续决定执行哪条指令的过程是解耦的.

这里实际上存在 Issue 一词的术语差异. 在这段教材的语境中, Issue 更接近现代乱序处理器中所说的 Dispatch, 即将指令送入乱序执行窗口. 而现代微架构讨论中的 Issue 通常指 Scheduler 从 Issue Queue 中选择就绪指令并送往执行单元.

![前端线程选择与后端指令调度的解耦](assets/smt-issue-queue.svg)

由于 Issue Queue 的存在, 前端的线程选择和后端的指令选择在时间上被解耦了. 即使当前周期前端只处理 T0 的指令, 后端仍然可以执行此前进入 Issue Queue 的 T1 指令, 甚至同时发射 T0 和 T1 的指令.

因此, 以现代乱序流水线的术语来描述, 典型 SMT 处理器各个阶段的行为可以概括为:

| 流水线阶段 | 线程处理方式 |
|---|---|
| Fetch | 通常每拍选择一个线程取指 |
| Decode | 通常每拍处理一个线程的指令 |
| Rename / Allocate | 可能按线程交替处理 |
| Issue | 可以同时发射多个线程的指令 |
| Execute | 可以同时执行多个线程的指令 |
| Retire | 分别维护各线程的程序顺序 |

具体的资源共享, 分区和调度策略取决于微架构. 教材中的描述也有其出版时代的背景, 不能将其中的实现策略视为所有 SMT 处理器必须遵循的规则.

#### SMT 与乱序执行的关系

从乱序执行引擎的角度理解 SMT 非常自然:

- **OoO Execution:** 从同一个线程的乱序指令窗口中挖掘并行性.
- **SMT + OoO Execution:** 将这种并行性的挖掘范围扩展到多个线程.

对于后端 Scheduler 而言, 单线程内部可能存在大量 RAW 数据依赖, 但是不同线程之间不存在直接的架构寄存器数据依赖. 因此, 引入更多线程相当于给 Scheduler 提供了更多相互独立的候选指令, 增大了填满执行端口的概率.

最终形成的心智模型是:

**典型乱序 SMT 处理器 = 前端分时复用 (Time Multiplexing) + 后端同时共享 (Simultaneous Sharing).**

其中后端允许来自不同线程的指令在同一个周期内占用多个执行槽位, 才是 SMT 真正的定义特征.

#### FGMT 中的逐拍线程切换究竟发生在哪里?

在理解 SMT 的前后端解耦后, 我进一步产生了一个疑问: FGMT (Fine-grained Multithreading) 所谓的每一拍切换线程, 是否也是指发射后端? 它的前端有没有可能仍然连续几拍为同一个线程取指?

要区分经典 FGMT 的实现方式和它在 AQA 图中的抽象含义. AQA 那张图描述的是 execution slots 的使用情况. 从这个角度来说, FGMT 与 SMT 的区别在于同一拍能够从多少个线程中选择指令送往执行单元, 而不是如何取指.

传统的 FGMT 通常直接在流水线前端逐拍切换线程, 让不同线程的指令交错进入流水线.

![经典 FGMT 的 Barrel Processor 流水线示意](assets/fgmt-barrel-pipeline.svg)

这种设计比较简单, 不需要复杂的跨线程乱序调度机制. 同一时刻, 流水线的不同阶段可以处理不同线程的指令, 但同一拍不会从多个线程同时发射指令.

如果前后端通过指令队列解耦, 那么完全可以让前端连续几拍为同一个线程取指, 而后端逐拍切换所服务的线程.

![前端连续取指与后端逐拍线程切换的解耦](assets/fgmt-frontend-backend.svg)

这张图是一个假设各线程已有足够缓冲指令的教学示例, 而非特定处理器的实际实现. 这种行为依然符合 FGMT 的发射策略, 只不过前端的线程调度和后端的线程调度不再需要同步.

| 架构 | 前端线程选择 | 同一拍允许发射的线程数 |
|---|---|---|
| Coarse MT | 实现相关 | 1, 通常连续服务同一线程多个周期 |
| Fine MT | 实现相关, 经典设计逐拍切换 | 1, 可逐拍切换线程 |
| SMT | 实现相关 | 多个 |

所以, 我们应该把**前端线程调度策略**和**后端指令发射策略**看成两个相对独立的设计维度. 前面用于理解 SMT 的前后端解耦视角, 同样可以用于理解 FGMT. 两者真正的区别是, FGMT 在同一个发射周期内仍然只允许一个线程占用发射槽位, 而 SMT 解除了这一限制.

**参考资料:**

- Hennessy & Patterson, *Computer Architecture: A Quantitative Approach*, Chapter 3, Figure 3.31. 本次讨论依据该图及其图注, 未核对具体版次.
