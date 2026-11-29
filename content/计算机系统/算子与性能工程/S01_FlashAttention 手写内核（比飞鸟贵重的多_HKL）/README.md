# FlashAttention 手写内核（比飞鸟贵重的多_HKL）

**内容**：以 B 站 UP 主「比飞鸟贵重的多_HKL」的《Flash Atten》系列为主线，从标准 Attention 的访存瓶颈切入，经分块矩阵乘、naive／safe softmax、online softmax，一路推到 CUDA kernel 实现，再用 Occupancy Calculator 收尾调优，最后延伸到投机解码。

**选材说明**：主干是该 UP 主一支多 P 视频（BV1FM9XYoEQ5）的第 2–8 讲，按视频自身的推导顺序排列；《CUDA 调优指南》补寄存器压力与占用率部分；DSpark 一篇来自 vLLM 小课堂（INFX），作为 FlashAttention 之后的延伸。