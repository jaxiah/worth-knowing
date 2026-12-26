### 全双工模型的三种推理架构: Chunk Interleaving, Sync Channel Fusion, Async Autoregressive

**当时的场景:** 在研究 Skydive 式实时交互系统时, 我最初设想的是一种可打断的自回归模型: 如果有新输入, 就执行 Incremental Prefill; 如果没有, 就继续 Decode. 但在研究 Realtime-Venus 并实际跑通同声传译之后, 我发现全双工模型并不一定遵循这种推理机制, 因此进一步比较了几种不同的架构.

传统 LLM 的 Prefill 和 Decode 是两个相对明确的阶段. 模型开始生成后, 后续输入主要来自自身上一步的输出. 而全双工模型需要处理一个额外的问题: **正在自回归生成的同时, 外部世界仍然在不断产生新的输入.**

可以从两个角度理解不同架构之间的区别:

- 外部输入如何进入自回归序列?
- 模型的生成节奏是否与外部输入的时间轴绑定?

基于这两个问题, 我们归纳出了三种基本架构. 这是一种用于帮助理解推理机制的分类, 而不是严格互斥的学术分类.

![三种全双工推理架构的五泳道时序对比 (Gemini)](./assets/full-duplex-timing-interactive.svg)

图中的三种架构共享同一示意物理时间轴, 用 Clock / Event, User Input, GPU Compute, KV Cache 和 Speaker 五条泳道展示同一次用户打断在不同机制中的处理过程. 图中的延迟, GPU 活跃率, 上下文更新及 KV 回滚均为教学示意, 并非真实模型的 GPU Trace, 也不代表所有模型的具体实现.

[交互版 SVG](./assets/full-duplex-timing-interactive.svg) (下载后用浏览器打开, 可调整打断时刻) | [原时序对比图](./assets/full-duplex-timing.svg)

#### A. Chunk Interleaving (块交错)

代表模型: Realtime-Venus, MiniCPM-o 4.5.

将连续的外部输入切分成固定时间长度的 Chunk. 每次接收新的输入块, 更新已有 Context, 然后进行一小段自回归生成. 当前 Chunk 结束后, 等待下一输入块驱动后续推理.

其自回归序列可以简化理解为:

```text
[Input₁][Output₁][EOC][Input₂][Output₂][EOC]...
```

我最初以为 Micro-turn 只是在正常 Decode 过程中设置一个检查边界, 到达边界后判断是否有新输入. 但 Venus 的机制并不完全如此. 它经过训练, 能够主动输出 End of Chunk 之类的控制 Token, 将一次长回复分散到多个 Chunk 中生成.

这里有一个重要区别: End of Chunk 不代表整个回复结束, 但意味着当前 Chunk 的生成结束.

因此, 即使用户已经说完话, 也可以通过持续提供静音音频块驱动模型完成剩余的长回复. 如果完全停止提供输入块, 且 Runtime 不自行补充输入, 后续生成也会停止.

这也是为什么这种架构能够实现同声传译: 用户持续输入中文语音, 模型在不同 Chunk 中不断生成英语输出, 而不需要等待整段中文结束.

普通 LLM 也可以通过 `max_output_tokens` 模拟有限长度的 Decode, 但这并不等价于经过训练的 Chunk Interleaving. 后者具备在块边界主动选择是否输出, 何时暂停以及如何继续表达的能力.

#### B. Sync Channel Fusion (同步通道融合)

代表模型: Moshi, Haru.

与 A 在序列维度交错输入和输出不同, B 将外部输入与模型自身的历史输出融合在同一个时间步中.

每个时间步的生成既依赖之前的自回归状态, 也依赖当前到达的外部输入. 可以抽象为:

$$
y_t \sim p_\theta(y_t \mid x_{\leq t}, y_{\lt t})
$$

这有一点类似于传统 Seq2Seq 中 Decoder 同时依赖 Encoder 信息和自身历史输出的机制, 只是这里的外部输入也在不断增长.

在 Haru 中, 用户音频 latent, 模型自身音频 latent 和文本 embedding 可以融合到主序列的同一个位置. 在 Moshi 中, Temporal Transformer 与 Depth Transformer 共同处理时间维度和帧内多个音频 Codebook.

这种方式天然适合持续语音交互, 但也引出了我当时的另一个疑问: 如果每个时间步是 80ms, 那主序列每秒只能推进 12.5 个位置. 如果模型需要生成一个包含大量 Token 的 Tool Call, 是否也必须等待很多个时间步?

这取决于模型如何组织输出通道和帧内生成. 但如果文本生成严格绑定于时间步, 长文本推理和复杂工具参数生成就可能受到真实时间轴的限制.

需要区分的是, 12.5 个时间步/s 并不意味着模型底层只能生成 12.5 个 Token/s. 一个时间步内部仍然可以包含多个音频或文本 Token 的生成.

#### C. Async Autoregressive (异步自回归)

代表模型: EdgeIn-Omni.

这种架构将外部输入的到达节奏与自回归生成的节奏解耦.

在没有需要处理的新输入时, 模型可以按照推理引擎自身的速度持续 Decode, 不必主动生成 End of Chunk 或等待下一个外部时间步. 当新的输入到达时, Runtime 在适当的调度边界处理它, 判断是否需要干预当前生成.

可能的处理方式包括:

- 忽略无关输入, 继续生成.
- 暂停生成, 进行交互判断后恢复.
- 注入新输入后继续生成.
- 取消当前生成, 基于更新后的 Context 重新生成.

EdgeIn-Omni 的公开 Runtime 更接近其中的暂停, 独立交互判断, 恢复或取消机制, 而不是简单地将所有新输入直接插入正在生成的自回归序列.

这与我最初设想的可打断式自回归模型比较接近. **调度边界并不等于生成边界.**

因此, 这种架构不需要为了实时交互而必然将一个长回复拆成多个固定时间块, 也不需要将文本生成速度严格绑定于音频帧率.

#### 三种架构的核心区别

| | A. Chunk Interleaving | B. Sync Channel Fusion | C. Async Autoregressive |
|---|---|---|---|
| 基本单元 | Chunk | Timestep | 自回归 Token / 调度事件 |
| 输入输出关系 | 序列内交错 | 同一时间步融合 | 异步推进 |
| 生成与时间轴 | 块级绑定 | 时间步级绑定 | 相对解耦 |
| 无新输入时 | 需要后续 Chunk 或补充输入驱动 | 依赖后续时钟步 | 可以持续 Decode |
| 新输入处理 | 下一个 Chunk | 下一个 Timestep | 调度边界 |
| 代表模型 | Venus | Moshi, Haru | EdgeIn |

三者的本质区别并不是是否使用 Transformer 或 Autoregressive Decoding, 而是**如何协调模型的逻辑生成时间轴与外部世界的物理时间轴**.

A 通过分块交错实现协调, B 通过同步融合实现协调, C 则通过异步调度实现协调.

这些机制也可以混合使用. 例如 Duplex-Text-1 在普通交互中按固定 Tick 推进, 但进入 Tool Call 时允许在同一个逻辑时间步内连续生成调用参数. 这说明自回归序列位置与交互时间位置并不一定需要一一对应.

此外, 全双工推理与复杂任务的异步执行是两个不同的问题. 不论前端采用哪种架构, 系统都可以另外引入 Background Model, 独立推理分支或并发 Agent Loop, 让复杂任务在实时交互之外持续推进. 这一层的讨论见 [实时响应不等于异步执行: 从 Micro-turn 到 Fork](./async-interaction-models.md).

**参考资料:**

- [Realtime-Venus](https://arxiv.org/abs/2609.13814)
- [MiniCPM-o 4.5: Towards Real-Time Full-Duplex Omni-Modal Interaction](https://arxiv.org/abs/2604.27393)
- [Moshi: A Speech-Text Foundation Model for Real-Time Dialogue](https://arxiv.org/abs/2410.00037)
- [Haru-4B](https://www.higurashi.ai/haru4b/)
- [EdgeIn-Omni-2B](https://github.com/EdgeInstant/EdgeIn-Omni-2B)
- [EdgeIn Duplex Runtime 源码](https://github.com/EdgeInstant/EdgeIn-Omni-2B/blob/main/edgeinstant/runtime/duplex.py)
- [Duplex-Text-1](https://huggingface.co/Trelis/Duplex-text-1)
