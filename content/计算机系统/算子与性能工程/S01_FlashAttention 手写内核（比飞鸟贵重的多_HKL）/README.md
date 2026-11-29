# FlashAttention 手写内核（比飞鸟贵重的多_HKL）

**内容**：以 B 站 UP 主「比飞鸟贵重的多_HKL」的《Flash Atten》系列为主线，从标准 Attention 的访存瓶颈切入，经分块矩阵乘、naive／safe softmax、online softmax，一路推到 CUDA kernel 实现，再用 Occupancy Calculator 收尾调优，最后延伸到投机解码。

**选材说明**：主干是该 UP 主一支多 P 视频（BV1FM9XYoEQ5）的第 2–8 讲，按视频自身的推导顺序排列；《CUDA 调优指南》补寄存器压力与占用率部分；DSpark 一篇来自 vLLM 小课堂（INFX），作为 FlashAttention 之后的延伸。

## 目录

### 1.1 比飞鸟贵重的多_HKL（Flash Atten · BV1FM9XYoEQ5）

- 1.1.1 第02讲 寻找切入点
- 1.1.2 第04讲 三个矩阵相乘合并
- 1.1.3 第05讲 naive & safe softmax
- 1.1.4 第06讲 online softmax（重制版）
- 1.1.5 第07讲 online softmax 与 value 的点积优化
- 1.1.6 第08讲 CUDA 算子解析
- 1.1.7 用 Occupancy Calculator 算清寄存器与 block 大小对占用率的影响

### 1.2 vLLM 小课堂（INFX）

- 1.2.1 第12讲 DSpark 当下最强投机解码详解