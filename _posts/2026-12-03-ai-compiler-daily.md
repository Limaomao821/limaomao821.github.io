---
layout: default
categories: [ai-compiler, daily]
title: "PUD 可重定向编译与 GPU kernel 竞态自动化验证同日取得进展"
date: 2026-12-03
generation_mode: "deepseek"
window_since: "2026-12-02T08:00:00+08:00"
cutoff_at: "2026-12-03T08:00:00+08:00"
---

# PUD 可重定向编译与 GPU kernel 竞态自动化验证同日取得进展

## 今日概览

今日两条消息分别聚焦存内计算编译与 GPU kernel 正确性验证。Pudding 提出基于 MLIR 的端到端可重定向编译框架，将架构描述作为编译流程的一等对象，在多个 Processing-Using-DRAM 目标上以同一套 passes 匹配甚至超越手工优化编译器。TensorRace 则是首个自动化验证现代 GPU kernel data-race freedom 的框架，以 happens-before graph 和 well-formedness conditions 支撑异步操作排序，在 345 个真实 kernel 上发现 12 个新的有害 data race 并被开发者修复。

## 重点变化

### 1. Pudding: A Retargetable Compiler for Processing-Using-DRAM Systems

该论文提出 Pudding，一个基于 MLIR、面向 Processing-Using-DRAM 架构的端到端可重定向编译框架，核心做法是把架构描述作为编译流程的一等对象，重定向新架构只需提供其描述。在张量级，编译通过 bit-slicing、混合精度分配和基于整数线性规划的放置来减少 PUD 命令数量与跨 bank 数据移动；在逻辑级，编译用 equality saturation 探索布尔网络实现，重写规则与代价函数直接由架构描述推导。作者以同一套编译 passes 在多个 PUD 目标上评估代表性工作负载，结果匹配并在若干情形下超越特定架构的手工优化编译器。

**为什么重要：** PUD 等存内计算架构碎片化严重，此前每套新硬件往往需要针对性的手工编译优化，工具链成本高且难以复用。把架构描述一等化后，张量级与逻辑级的优化可以跨目标共享，为新兴内存计算硬件的编译支持提供了可扩展路径，也有助于这类架构更快进入实际工作负载。

**涉及层级：** `tensor_ir`、`optimization`、`kernel_codegen`、`hardware_backend`

**来源：** [原始来源 1](https://arxiv.org/abs/2611.30446v2)

**事件评分：** 65.0/100

### 2. TensorRace: Verifying Data-Race Freedom of Modern GPU Kernels

TensorRace 是首个能够自动化验证现代 GPU kernel data-race freedom 的框架，重点解决此前验证器无法处理通用 kernel 输入下异步操作的问题。它构建 happens-before graph 统一刻画同步与异步操作及其顺序关系，提出五个 well-formedness conditions，使满足条件的 kernel 可以仅凭静态 occurrence counts 对异步操作进行可靠排序，而无需直接推理 runtime barrier phases 与线程交错。随后框架用 SMT solver 检查 happens-before graph 是否对每对冲突内存操作建立了顺序，并引入一系列 SMT 精度与效率优化。作者在 Rocq 中机械化证明了 soundness，并在来自四个库的 345 个真实 GPU kernel（含 DeepSeek V4、Kimi Linear 组件及常见机器学习算子）上针对 NVIDIA Hopper 与 Blackwell 架构验证，发现 12 个新的有害 data race，全部得到开发者确认并修复。

**为什么重要：** TMA、异步 barrier 等异步操作在现代 GPU kernel 中愈发常见，而 data race 是难以复现和调试的正确性隐患。TensorRace 将这类 kernel 的竞态检查自动化，并用 Rocq 机械化 soundness 证明提升工具可信度；其在前沿模型组件中发现并促成修复 12 个真实 race，也说明现有测试与人工审查难以覆盖此类缺陷。

**涉及层级：** `kernel_codegen`、`hardware_backend`、`runtime`

**来源：** [原始来源 1](https://arxiv.org/abs/2612.03145v1)

**事件评分：** 61.6/100

## 值得继续观察

- Pudding 在更多 PUD 目标上的重定向成本与实际部署效果
- TensorRace 向 AMD 或其他 GPU 后端扩展的可行性
- TensorRace 发现的 12 个 race 修复后是否带来性能回归

## 数据与生成说明

- 采集窗口：`2026-12-02T08:00:00+08:00` 至 `2026-12-03T08:00:00+08:00`
- 生成模式：`deepseek`
- 文章由程序根据一手来源生成；性能结论应以链接中的原始配置为准。
- 原始条目：NVIDIA 3 条，PyTorch 1 条，arXiv 3 条，llvm/llvm-project 1 条
