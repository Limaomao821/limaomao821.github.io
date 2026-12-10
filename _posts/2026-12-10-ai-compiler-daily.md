---
layout: default
categories: [ai-compiler, daily]
title: "分支式推理状态编译、Blackwell 线性注意力内核与 TPU 内核形式化验证同日登场"
date: 2026-12-10
generation_mode: "deepseek"
window_since: "2026-12-09T08:00:00+08:00"
cutoff_at: "2026-12-10T08:00:00+08:00"
---

# 分支式推理状态编译、Blackwell 线性注意力内核与 TPU 内核形式化验证同日登场

## 今日概览

2026 年 12 月 9 日有三项工作覆盖编译器栈的不同层次。StateCake 把分支式 LLM 推理的版本化循环状态组织成树，通过行级写时复制和日志前缀共享 checkpoint，并用编译器生成专用 GPU kernel、由规划器在显存预算内选择布局。Flash-GDN2 面向 Gated DeltaNet-2 提供带谱范数证书的 warp 级投影求解器和覆盖多种场景的 Blackwell JIT 内核，在 B200 上相对 Triton 与 cuDNN FROST 取得显著加速。LePallas 在 Lean 4 中直接在 Mosaic MLIR 上验证 TPU Pallas kernel 的执行安全与 JAX 等价性，并在开源 kernel 集中检出多起真实违规。

## 重点变化

### 1. StateCake: Compiling Versioned Recurrent State for Branched LLM Inference

StateCake 是一个面向分支式 LLM 推理的运行时与编译器。它把版本化循环状态组织成树形结构，让分支共享状态又保持更新隔离；稀疏更新采用行级 copy-on-write，密集更新则记录更新日志并从公共日志前缀构建共享 checkpoint。编译器从模型更新规则生成专用 GPU kernel，规划器在 GPU 显存预算内选择预测运行最快的布局。在 beam search 配合 Sparse Delta Memory 时，峰值分支状态显存相比全量复制最高降低 152 倍，SDM 并行采样场景相比单层 copy-on-write 最高降低 32.5 倍。

**为什么重要：** 树搜索、并行采样等分支式推理中，每个分支复制完整状态会迅速耗尽显存，而盲目的共享又会破坏更新隔离。StateCake 把状态管理提升到编译层面，按更新稀疏度自适应地在共享与复制之间取舍，并让布局选择由成本模型驱动，为大规模分支推理的显存瓶颈提供了系统化的解法。

**涉及层级：** `optimization`、`kernel_codegen`、`runtime`

**来源：** [原始来源 1](https://arxiv.org/abs/2612.14411v1)

**事件评分：** 74.8/100

### 2. Flash-GDN2 (Part 1): Fast and Spectrally Bounded Gated DeltaNet-2 on Blackwell

Flash-GDN2 针对 Gated DeltaNet-2 训练发散和 Triton 内核性能落后 FlashAttention 4 的问题，提出 warp-register 的 kkt_frob 求解器，用于固定 D 维最近点椭球投影，附 BF16 Qτ 谱范数证书和线性时间隐式 VJP；同时提供基于 CuTe DSL 与 Triton 的 Python-JIT Blackwell (SM100) 内核套件，覆盖 dense、varlen、GVA、TP proxy、decode 与 FP8 状态池化等场景。在 B200 上相对 NVlabs Triton 预填充加速 2.9 到 4.5 倍、训练加速 3.8 到 6.0 倍且显存降低 62.7%，相对 cuDNN 9.26 FROST 训练加速 1.50 到 2.47 倍、单 token 解码加速 4.2 到 6.1 倍，并在公开 1.45B checkpoint 上零重训降低长上下文困惑度。

**为什么重要：** 线性注意力类模型在长上下文上以更低显存换取效率，但谱范数失控会导致训练发散，通用内核也难以榨出新硬件的带宽。Flash-GDN2 同时解决数值稳定与 Blackwell 内核性能两个问题，说明面向特定模型家族做内核代码生成并施加谱界约束可以显著改善这类模型的可用性，其 FP8 状态池化与零溢出的实现也为新硬件上的高带宽利用提供了参考。

**涉及层级：** `kernel_codegen`、`hardware_backend`、`benchmark`

**来源：** [原始来源 1](https://arxiv.org/abs/2612.14177v1)

**事件评分：** 64.8/100

### 3. LePallas: Lean-Assisted Formal Verification of TPU Pallas Kernels

LePallas 是基于 Lean 4 的形式化验证框架，直接在 Mosaic MLIR 上验证 TPU Pallas kernel。执行安全 workflow 把 lowered IR 解析为 AST，对照 TPU grids、VMEM 与异步 DMA 的 Lean 4 执行模型，证明 tiling、片上内存规则与 DMA race-free；JAX 等价性 workflow 通过两个独立 translator 把 kernel 的 Mosaic MLIR 与 JAX reference 编码到共同的 Lean 4 value model，证明功能与数值一致。在 202 个开源 TPU Pallas kernel 中为 138 个提供执行安全认证，64 个未认证中有 26 个确认违规；在 240 个 kernel 中为 155 个提供 JAX 等价性认证，85 个未认证中有 39 个确认违规。

**为什么重要：** TPU 类 kernel 的 tiling 和异步 DMA 错误通常隐蔽且难以复现，测试很难穷尽所有执行路径。LePallas 把形式化验证下沉到编译器 lowering 之后的 IR 层而非手写源码层，从而覆盖真实的代码生成结果，并在开源 kernel 集中实测检出多起真实违规，说明形式化方法可以成为生产编译器工具链中切实可行的质量关卡。

**涉及层级：** `tensor_ir`、`kernel_codegen`、`hardware_backend`

**来源：** [原始来源 1](https://arxiv.org/abs/2612.14168v1)

**事件评分：** 62.5/100

## 值得继续观察

- StateCake 状态树、copy-on-write 与布局规划器
- Flash-GDN2 kkt_frob 谱范数证书与 FP8 状态池化
- LePallas 对 Mosaic MLIR 的 Lean 4 形式化验证
- Blackwell SM100 上 CuTe DSL 与 Triton 的 Python-JIT 内核
- TPU Pallas kernel 的执行安全与 JAX 等价性认证

## 数据与生成说明

- 采集窗口：`2026-12-09T08:00:00+08:00` 至 `2026-12-10T08:00:00+08:00`
- 生成模式：`deepseek`
- 文章由程序根据一手来源生成；性能结论应以链接中的原始配置为准。
- 原始条目：NVIDIA 1 条，arXiv 5 条
