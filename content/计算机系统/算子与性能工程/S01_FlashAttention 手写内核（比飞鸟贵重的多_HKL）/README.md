# FlashAttention 手写内核（比飞鸟贵重的多_HKL）

**内容**：以 B 站 UP 主「比飞鸟贵重的多_HKL」的《Flash Atten》系列为主线，从标准 Attention 的访存瓶颈切入，经分块矩阵乘、naive／safe softmax、online softmax，一路推到 CUDA kernel 实现，再用 Occupancy Calculator 收尾调优，最后延伸到投机解码。

**选材说明**：主干是该 UP 主一支多 P 视频（BV1FM9XYoEQ5）的第 2–8 讲，按视频自身的推导顺序排列；《CUDA 调优指南》补寄存器压力与占用率部分；DSpark 一篇来自 vLLM 小课堂（INFX），作为 FlashAttention 之后的延伸。

## 目录

### 1.1 切入点：标准 Attention 的访存瓶颈

- 1.1.1 第02讲 寻找切入点

### 1.2 分块矩阵乘法：消灭 N×N 中间矩阵

- 1.2.1 第04讲 三个矩阵相乘合并

### 1.3 Softmax 的数值稳定与在线化

- 1.3.1 第05讲 naive & safe softmax
- 1.3.2 第06讲 online softmax（重制版）
- 1.3.3 第07讲 online softmax 与 value 的点积优化

### 1.4 CUDA 内核实现与调优

- 1.4.1 第08讲 CUDA 算子解析
- 1.4.2 用 Occupancy Calculator 算清寄存器与 block 大小对占用率的影响

### 1.5 延伸：投机解码

- 1.5.1 第12讲 DSpark 当下最强投机解码详解