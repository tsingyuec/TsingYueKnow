# FlashAttention 手写内核（比飞鸟贵重的多_HKL）

编号：S01 · 类型：系列课程 · 规模：2 讲 / 13 小节（约 6 小时 22 分）。

**内容**：从标准 Attention 的访存瓶颈切入，经分块矩阵乘、naive／safe softmax、online softmax，一路推到 CUDA kernel 实现，最后延伸到投机解码。这一门是理解 FlashAttention 为什么能省掉 N×N 中间矩阵的完整推导链——每一步都从公式出发，落到具体的 kernel 写法。

**选材说明**：比飞鸟贵重的多_HKL 那门《Flash Attention 学习过程详解》是主干，按视频自身的推导顺序取第 1–7 讲；第2讲汇集六支投机解码讲解（vLLM 小课堂 DSpark 为骨架，另五支补原理、变体、工程实现与综述），作为 FlashAttention 之后的延伸。全部为中文。

## 课程目录

- 第1讲 Flash Attention学习过程【详】解（比飞鸟贵重的多_HKL） — [BV1FM9XYoEQ5](https://www.bilibili.com/video/BV1FM9XYoEQ5/)（2:21:37）
  - 1.1 寻找切入点 — [p=2](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=2)（14:16）
  - 1.2 三个矩阵相乘合并 — [p=4](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=4)（14:56）
  - 1.3 naive & safe softmax — [p=5](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=5)（8:36）
  - 1.4 online softmax（重制版） — [p=6](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=6)（17:38）
  - 1.5 online softmax 与 value 的点积优化 — [p=7](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=7)（15:37）
  - 1.6 cuda 算子解析 — [p=8](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=8)（18:00）

- 第2讲 投机解码专题（vLLM 小课堂 DSpark + 五支中文讲解） — [BV18E3u63EdR](https://www.bilibili.com/video/BV18E3u63EdR/)（合计约 4 小时 23 分）
  - 2.1 投机解码为什么无损：从接受长度到 DSpark 的并行草稿修正 — [BV18E3u63EdR](https://www.bilibili.com/video/BV18E3u63EdR/)（1:12:57）
  - 2.2 投机解码的草稿模型是怎么训出来的：数据、损失与跨集群隐藏状态通路 — [BV18E3u63EdR](https://www.bilibili.com/video/BV18E3u63EdR/)（1:12:57）
  - 2.3 投机解码入门：小模型打草稿，大模型无损验证 — [BV1zV5i6gEZT](https://www.bilibili.com/video/BV1zV5i6gEZT/)（22:01）
  - 2.4 不用独立草稿模型的三种投机解码：MTP、EAGLE 与 DFlash 原理与代码 — [BV11aG66dEau](https://www.bilibili.com/video/BV11aG66dEau/)（16:48）
  - 2.5 投机解码工程实践：草稿模型、验证算法与接受率优化 — [BV1Q5KWzQEhn](https://www.bilibili.com/video/BV1Q5KWzQEhn/)（57:03）
  - 2.6 推测解码全景：从自回归瓶颈到 Spec-Bench 统一评测 — [BV1Tm411Z78w](https://www.bilibili.com/video/BV1Tm411Z78w/)（1:08:32）
  - 2.7 DSpark 为什么快：半自回归草稿加置信度调度 — [BV1JEMy67Evx](https://www.bilibili.com/video/BV1JEMy67Evx/)（38:44）

## 视频链接

- 第1讲：https://www.bilibili.com/video/BV1FM9XYoEQ5/
- 第2讲：https://www.bilibili.com/video/BV18E3u63EdR/