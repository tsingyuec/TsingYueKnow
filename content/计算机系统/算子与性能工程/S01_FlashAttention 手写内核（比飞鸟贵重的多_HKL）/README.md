# S01 FlashAttention 手写内核（比飞鸟贵重的多_HKL）

编号：S01 · 类型：单 UP 主系统课 · 目录规模：8 篇博客（平铺结构，不分节/小节）。

> 本脉络以 B 站 UP 主 **比飞鸟贵重的多_HKL** 的《Flash Atten》系列为主线，按视频自身的推导顺序排列，另附一篇《CUDA 调优指南》与一篇 vLLM 小课堂的投机解码延伸篇。
> **目录为平铺结构**：每篇博客直接放在本目录下，配图统一放在 `assets/<博客名称>/`，不再建 `<节>/<小节>` 子目录。

## 脉络章程

**知识主线**：先找到学习复杂算子的切入点（标准 Attention 的访存灾难），再把 QKᵀ、softmax、PV 三个矩阵乘合并成一次分块循环，接着把 softmax 从三次遍历压到一次（online softmax），然后把在线 softmax 落到真正的 CUDA kernel 上，用 Occupancy Calculator 收尾调优，最后延伸到投机解码这一条「不减少计算量、靠一次验收多个 token 提速」的旁支。

**一句话范围**：只讲「一个人从零手写 FlashAttention」这一条线——从访存瓶颈的直觉，到 online softmax 的递推公式，到 CUDA kernel 的 grid/block 划分与寄存器压力；不展开 Triton 实现、不展开推理系统调度与分布式。

**学习入口 → 学习出口**：会写朴素 Attention、知道 shared memory 是什么 → 能独立推出 online softmax 的递推式，能说清 FlashAttention kernel 里每个 block 负责哪块输出、状态量（m、l、O）怎么在循环中更新，能用 Occupancy Calculator 判断寄存器压力对占用率的影响，能说清投机解码的收益边界。

**完整问题链**：
1. 切入点：为什么标准 Attention 慢？N×N 中间矩阵到底被读写了几次？
2. 分块合并：怎样把 QKᵀ → softmax → PV 三个矩阵乘合并，让中间结果留在 SRAM？
3. 数值稳定：naive softmax 为什么会 exp 溢出？safe softmax 为什么要三次遍历？
4. 在线化：怎样把「求最大值」和「求和」合并到一次遍历，并且边扫边累加输出？
5. 落 kernel：grid/block 怎么划分？SRAM 分块怎么切？状态量怎么写回？
6. 调优：寄存器数量和 block 大小怎样共同决定 occupancy？
7. 延伸：投机解码怎样在不改变输出分布的前提下，用一次前向验收多个草稿 token？

**与相邻脉络的关系**：上游是 GPU 存储层次（HBM / L2 / Shared Memory）与 Roofline 的通用知识；下游是各类推理引擎里 FlashAttention / FlashDecoding / PagedAttention 的工程实现。本脉络提供「公式怎么来、kernel 怎么写」的第一手推导，是理解后续所有注意力优化的地基。

## 目录

| # | 讲次 | 博客 | 状态 | 视频来源 |
| --- | --- | --- | --- | --- |
| 1 | 第02讲 | [寻找切入点](第02讲_寻找切入点.md) | DONE | [【Flash Atten】1.寻找切入点](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=2) · 比飞鸟贵重的多_HKL |
| 2 | 第04讲 | [三个矩阵相乘合并](第04讲_三个矩阵相乘合并.md) | DONE | [【Flash Atten】3.三个矩阵相乘合并](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=4) · 比飞鸟贵重的多_HKL |
| 3 | 第05讲 | [naive & safe softmax](第05讲_naive&safe_softmax.md) | DONE | [【Flash Atten】4.naive & safe softmax](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=5) · 比飞鸟贵重的多_HKL |
| 4 | 第06讲 | [online softmax（重制版）](第06讲_online_softmax（重制版）.md) | DONE | [【Flash Atten】5.online softmax（重制版）](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=6) · 比飞鸟贵重的多_HKL |
| 5 | 第07讲 | [online softmax 与 value 的点积优化](第07讲_online_softmax与value的点积优化.md) | DONE | [【Flash Atten】6.online softmax 与 value 的点积优化](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=7) · 比飞鸟贵重的多_HKL |
| 6 | 第08讲 | [CUDA 算子解析](第08讲_cuda算子解析.md) | DONE | [【Flash Atten】7.cuda 算子解析](https://www.bilibili.com/video/BV1FM9XYoEQ5/?p=8) · 比飞鸟贵重的多_HKL |
| 7 | 延伸 | [DSpark 当下最强投机解码详解](第12讲_DSpark当下最强投机解码详解.md) | DONE | [vLLM小课堂（十二）：DSpark，当下最强投机解码详解](https://www.bilibili.com/video/BV18E3u63EdR/) · vLLM 小课堂（INFX） |
| 8 | 附 | [用 Occupancy Calculator 算清寄存器与 block 大小对占用率的影响](用OccupancyCalculator算清寄存器与block大小对占用率的影响.md) | DONE | [【CUDA调优指南】Occupancy Calculater p01](https://www.bilibili.com/video/BV1WNrHY5EeP/?p=1) · 比飞鸟贵重的多_HKL |

> **缺口**：`BV1FM9XYoEQ5` 的 p=1（开篇/预告）与 p=3（第03讲）没有对应博客，保持空缺。
>
> **跨来源说明**：第 7 篇《DSpark》来自 vLLM 小课堂（INFX 直播课），不属于比飞鸟贵重的多_HKL 的系列，作为 FlashAttention 之后的延伸阅读收入本脉络。