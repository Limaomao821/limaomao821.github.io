---
layout: default
categories: [ai-compiler, daily]
title: "异构硬件编译新进展：可配置开源 GPU 适配、TPU 智能体核生成与近存计算全程序调度"
date: 2026-12-16
generation_mode: "deepseek"
window_since: "2026-12-15T08:00:00+08:00"
cutoff_at: "2026-12-16T08:00:00+08:00"
---

# 异构硬件编译新进展：可配置开源 GPU 适配、TPU 智能体核生成与近存计算全程序调度

## 今日概览

本期聚焦四条路线：Tailor 通过重写生成代码让未经修改的 Triton 与 PyTorch 跑在可配置开源 GPU Vortex 上；MaxKernel 用多智能体与实时编译器反馈为 TPU 生成可匹敌专家手工调优的 kernel；AdaExplore 以失败驱动的适配与保持多样性的搜索提升 Triton kernel 的 LLM 生成质量；CNMSearch 则以 MLIR 全程序 core 分配与权重常驻策略加速近存计算系统。共同主题是把硬件适配、自动调优与生成式搜索逐步交给编译器和智能体，减少对专家手工干预和实测遍历的依赖。

## 重点变化

### 1. Tailor: Compiling Triton and PyTorch for a Configurable Open GPU

Tailor 在 VOLT 基础上扩展，使未经修改的 Triton 和 PyTorch 程序能够运行在可配置的开源 GPU Vortex 上。其核心思路是保留现有 lowering 阶段与优化，通过重写生成代码来修订硬件相关决策；它分四个层次选择性适配 lowering，并按硬件配置决定是否应用配置相关优化。在周期级模拟器上，Tailor 无需 CPU fallback 即可运行 KernelBench 与五个 LLM，相对仅做合法化在 Triton 内核上取得 3.7 倍几何平均加速，LLM 解码加速 1.19 至 1.34 倍，优化选择与实测最优选项的差距在 4.2% 以内。

**为什么重要：** 它展示了一条把成熟 ML 编译栈带到新开放硬件的实用路径：不必分叉整个编译链或重写模型，只需在生成代码层面改写硬件相关决策。这降低了开源 GPU 生态接入主流 Triton 与 PyTorch 工作负载的门槛。

**涉及层级：** `frontend`、`optimization`、`kernel_codegen`、`hardware_backend`、`benchmark`

**来源：** [原始来源 1](https://arxiv.org/abs/2612.25381v1)

**事件评分：** 80.7/100

### 2. MaxKernel: Agentic Kernel Generation for TPUs

MaxKernel 是面向 TPU 的多智能体 kernel 生成系统，把 LLM 与实时编译器反馈结合起来，实现了三种开发范式：Human-in-the-Loop 的逐步协作设计、全自动且由 metric 与 trace 驱动的优化循环，以及基于图的自主搜索以进行全局设计空间探索。三种范式共享一组负责规划、实现、自调试、测试与硬件 profiling 的子智能体。系统在 JaxBench 的 50 个核任务及真实开源模型负载上评估，性能可匹配专家手工调优基线，且已开源。

**为什么重要：** TPU 等加速器的高性能 kernel 长期依赖稀缺的专家经验，MaxKernel 表明以编译器反馈为闭环的多智能体系统可以在标准基准上达到专家级水平，开源的实现也为可复现的智能体化 kernel 开发提供了起点。

**涉及层级：** `kernel_codegen`、`hardware_backend`、`benchmark`

**来源：** [原始来源 1](https://arxiv.org/abs/2609.04523v3)

**事件评分：** 79.5/100

### 3. AdaExplore: Failure-Driven Adaptation and Diversity-Preserving Search for Efficient Kernel Generation

AdaExplore 是面向性能关键 kernel 生成的 LLM agent 框架，不依赖 fine-tuning 或外部知识，而是通过累积执行反馈实现自我改进，分两个阶段同时提升正确性与优化性能：adaptation 阶段把反复出现的失败合成为可复用的 validity rules 记忆，让后续生成保持在可行集内；search 阶段以树形结构组织候选 kernel，在小步局部精修与大幅结构重生成之间交替探索局部最优之外的优化空间。在 KernelBench Level-2 与 Level-3 上使用 GPT-5-mini，100 步内三次运行的平均加速分别为 2.90±0.22 倍和 1.70±0.16 倍，且随计算量增加继续提升。

**为什么重要：** Triton 等 DSL 在 LLM 预训练数据中代表性不足，正确性与局部最优是主要瓶颈。AdaExplore 用失败反馈记忆和保持多样性的搜索说明，改进闭环机制本身可能比单纯增大模型更有效，为 kernel 自动优化提供了新的方法论。

**涉及层级：** `kernel_codegen`、`benchmark`

**来源：** [原始来源 1](https://arxiv.org/abs/2604.16625v3)

**事件评分：** 78.8/100

## 论文速递

### 1. CNMSearch: Residency-Preserving Whole-Program Compilation for Compute-Near-Memory Systems

CNMSearch 是面向 Compute-Near-Memory 系统的 MLIR 编译器，对整个程序联合分配设备 cores，允许算子共享 core groups 以保持 weights 常驻内存、避免连续算子间的权重重分发，并且只在最终分配下确实有利时才把算子 offload 到设备。为避免在设备上逐一实测，它通过在 schedule space 上的搜索结合含 host–device 传输的 cost model 来估算每个算子在各 core count 下的延迟。在真实 UPMEM 系统上，单算子基准中生成的 kernel 平均比逐候选实测的 ATiM autotuner 快 11%、最差慢 5%；端到端 transformer 模型上二进制最高比 host CPU 快 1.30 倍（平均 1.1 倍），主要来自 host 与 device 的并发执行。

**为什么重要：** 近存计算的收益常被权重搬移与传输开销抵消，CNMSearch 表明编译期的全程序 core 分配和权重常驻策略可以超越穷举式实测调优，且 host 与 device 并发才是端到端加速的关键来源，为存内计算编译提供了新的优化思路。

**涉及层级：** `optimization`、`kernel_codegen`、`runtime`、`hardware_backend`、`benchmark`

**来源：** [原始来源 1](https://arxiv.org/abs/2612.24197v1)

**事件评分：** 77.2/100

## 值得继续观察

- Tailor 的生成代码重写式适配能否推广到 Vortex 之外的其他开放 GPU 架构
- MaxKernel 开源实现的可复现性及在 JaxBench 之外负载上的泛化表现
- AdaExplore 的失败记忆与树搜索机制在不同 LLM 后端和更大规模搜索预算下的稳定性
- CNMSearch 的全程序 core 分配与权重常驻策略在 UPMEM 以外近存或存内计算系统上的适用性

## 数据与生成说明

- 采集窗口：`2026-12-15T08:00:00+08:00` 至 `2026-12-16T08:00:00+08:00`
- 生成模式：`deepseek`
- 文章由程序根据一手来源生成；性能结论应以链接中的原始配置为准。
- 原始条目：NVIDIA 2 条，arXiv 7 条，llvm/llvm-project 1 条
