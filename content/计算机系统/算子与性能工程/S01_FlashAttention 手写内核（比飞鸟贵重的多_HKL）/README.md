# FlashAttention 手写内核（比飞鸟贵重的多_HKL）

编号：S01 · 类型：系列课程 · 规模：3 讲 / 8 小节（约 2 小时 59 分）。

**内容**：从标准 Attention 的访存瓶颈切入，经分块矩阵乘、naive／safe softmax、online softmax，一路推到 CUDA kernel 实现，再用 Occupancy Calculator 收尾调优，最后延伸到投机解码。这一门是理解 FlashAttention 为什么能省掉 N×N 中间矩阵的完整推导链——每一步都从公式出发，落到具体的 kernel 写法。

**选材说明**：比飞鸟贵重的多_HKL 那门《Flash Attention 学习过程详解》是主干，按视频自身的推导顺序取第 1–7 讲；《CUDA 调优指南》补寄存器压力与占用率部分；DSpark 一篇来自 vLLM 小课堂，作为 FlashAttention 之后的延伸。全部为中文。

## 课程目录

- 第1讲 Flash Attention学习过程【详】解（比飞鸟贵重的多_HKL） — [BV1FM9XYoEQ5](https://www.bilibili.com/video/BV1FM9XYoEQ5/)（2:21:37）
  - 1.1 寻找切入点 — [p=2](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=2)（14:16）
  - 1.2 三个矩阵相乘合并 — [p=4](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=4)（14:56）
  - 1.3 naive & safe softmax — [p=5](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=5)（8:36）
  - 1.4 online softmax（重制版） — [p=6](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=6)（17:38）
  - 1.5 online softmax 与 value 的点积优化 — [p=7](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=7)（15:37）
  - 1.6 cuda 算子解析 — [p=8](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=8)（18:00）

- 第2讲 【CUDA调优指南】Occupancy Calculater（比飞鸟贵重的多_HKL） — [BV1WNrHY5EeP](https://www.bilibili.com/video/BV1WNrHY5EeP/)（42:00）
  - 2.1 用 Occupancy Calculator 算清寄存器与 block 大小对占用率的影响 — [p=1](https://www.bilibili.com/video/BV1WNrHY5EeP/?p=1)（16:54）

- 第3讲 vLLM小课堂（十二）：DSpark，当下最强投机解码详解（vllm_project） — [BV18E3u63EdR](https://www.bilibili.com/video/BV18E3u63EdR/)（1:12:57）
  - 3.1 DSpark 当下最强投机解码详解 — [完整视频](https://www.bilibili.com/video/BV18E3u63EdR/)（1:12:57）

## 视频链接

- 第1讲：https://www.bilibili.com/video/BV1FM9XYoEQ5/
- 第2讲：https://www.bilibili.com/video/BV1WNrHY5EeP/
- 第3讲：https://www.bilibili.com/video/BV18E3u63EdR/