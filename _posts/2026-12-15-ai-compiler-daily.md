---
layout: default
categories: [ai-compiler, daily]
title: "IREE 3.15 落地 PowerPC 与 Hexagon 目标，LLM 驱动的内核优化研究同日集中发布"
date: 2026-12-15
generation_mode: "deepseek"
window_since: "2026-12-14T08:00:00+08:00"
cutoff_at: "2026-12-15T08:00:00+08:00"
---

# IREE 3.15 落地 PowerPC 与 Hexagon 目标，LLM 驱动的内核优化研究同日集中发布

## 今日概览

2026 年 12 月 14 日，IREE 发布 v3.15.0，带来 ppc64le CPU 目标、实验性 Qualcomm Hexagon DSP 目标、设备分配上限支持以及多项正确性修复。同日公开三项内核优化研究：在 MLIR 中扩展 Autovesk 的全局 SIMD packing 方法、用 LLM agents 自动规划训练融合的 KernelFuser，以及将 CUDA kernel 优化形式化为代码优化任务的 EvoEngineer。

## 重点变化

### 1. Release v3.15.0

IREE 发布 v3.15.0。新增 ppc64le CPU 目标，PowerPC 后端进入默认 CPU 目标集，ELF loader 支持 PowerPC 重定位；同时引入实验性的 Qualcomm Hexagon DSP 目标，通过 opt-in 的 hexagon device 与 target backend 序列化并链接已处于 LLVM dialect 的 dispatch。该版本支持设备分配上限：超过资源上限的大常量沿最外层非单位维度分片，result 与 transient 分配被拆分，新增 --iree-dispatch-creation-max-dispatch-binding-size 限制单个 dispatch 绑定的字节数。conv_nchwc ukernel 新增 arm64 NEON f32 tile 与 s8×s8→s32 dotprod tile，iree_codegen.inner_tiled 改用 mmt4d 成本模型选择分布 tile，多用途权重经数据 tiling 后只存储一份。此外修复了 rotary embedding 位置超过 256 时出错、topk 值-索引配对错误等正确性问题，运行时 HAL 及 CUDA、HIP、AMDGPU、Vulkan 后端支持动态形状产生的空张量、空 binding range 与部分空 workgroup grid。

**为什么重要：** 新增的 PowerPC 与 Hexagon 目标扩展了 IREE 的硬件覆盖面，而设备分配上限机制正是为 DSP 这类每块分配都有严格上限的目标设计，配合绑定大小限制让 dispatch 能映射进有限地址空间。rotary embedding 与 topk 的正确性修复直接影响大模型推理，空张量支持则让动态形状在更多运行时后端上可用。

**涉及层级：** `frontend`、`graph_ir`、`tensor_ir`、`optimization`、`kernel_codegen`、`hardware_backend`、`runtime`

**来源：** [原始来源 1](https://github.com/iree-org/iree/releases/tag/v3.15.0)

**事件评分：** 82.5/100

### 2. Improving Global SIMD Packing for Static Kernels with Irregular Memory Accesses

这项研究在 MLIR 中实现并扩展了 Autovesk 的全局 SIMD packing 方法。Autovesk 完全展开静态内核，将标量操作与内存访问分组，并探索替代 packing 以构建完整的向量图；该实现支持基于整数线性规划的 pack 选择、动态规划的 lane ordering 以及 LLVM SLP 成本模型。作者进一步提出 Autovesk+idiom，识别可由非 SIMD 指令实现的指令模式。实验显示 Autovesk+idiom 相对 LLVM 的 SLP vectorizer 加速 1.08× 至 1.14×，相对原版 Autovesk 加速 1.14× 至 1.23×。

**为什么重要：** 本地向量化器只能做有限范围的决策，全局 packing 通过整体构建向量图并借用成本模型发现更优的打包方式；idiom 扩展则表明某些指令模式用标量指令实现反而更快，提醒向量化并非总是最优选择。

**涉及层级：** `optimization`、`kernel_codegen`、`benchmark`

**来源：** [原始来源 1](https://arxiv.org/abs/2612.21880v1)

**事件评分：** 75.8/100

### 3. KernelFuser: Automating Kernel Fusion with LLM Agents

KernelFuser 使用 LLM agents 在 PyTorch module 的前向与反向图上规划 kernel fusion，并让 agent 编写融合内核。固定 gates 只接受既保持每个 parameter update 不变、又快于最快 unfused 实现的内核；在写任何 kernel 之前，一个 cost model 通过比较被移除与新增 kernel 的时间来预测 fusion 是否划算。该方法使工业 ranking 模型在 B200 GPU 上的训练吞吐提升超过 10%；在开放权重 LLM 上，融合注意力内核在 216 个 H200 配置中有 142 个通过 gates，agent 编写的 decode steps 在 78 个有效 A800 配置中有 57 个通过。

**为什么重要：** 输出正确的内核在训练中仍可能改变梯度更新，把 fusion 直接交给 LLM 存在风险；固定 gates 与前置 cost model 把正确性和收益验证制度化，减少无效生成，使 LLM 驱动的融合在生产训练中可用。

**涉及层级：** `optimization`、`kernel_codegen`、`benchmark`

**来源：** [原始来源 1](https://arxiv.org/abs/2612.21258v1)

**事件评分：** 72.7/100

## 论文速递

### 1. EvoEngineer: Mastering Automated CUDA Kernel Code Evolution with Large Language Models

EvoEngineer 将 CUDA kernel 优化形式化为带明确目标、约束与评估指标的代码优化任务，并提出首个系统化的基于 LLM 的代码演化框架，以在性能与正确性之间取得平衡。基于该框架的内核优化系统在 91 个真实 CUDA kernels 上取得平均中位加速 2.72×，代码有效性为 69.8%，并相对 PyTorch kernels 取得最高 36.75× 加速；在 50 个超过 2× 加速的操作中，有 28 个（56.0%）取得最高加速。

**为什么重要：** 把内核优化形式化为可评估的代码优化任务，为不同 LLM 优化方法的比较提供了统一基准；同时兼顾性能与正确性，说明演化式方法既能生成更快代码，又能保持可编译可运行。

**涉及层级：** `kernel_codegen`、`benchmark`

**来源：** [原始来源 1](https://arxiv.org/abs/2510.03760v2)

**事件评分：** 72.3/100

## 值得继续观察

- IREE 3.15 的 Hexagon DSP 后端与设备分配上限机制
- KernelFuser 的固定 gates 与前置 cost model
- EvoEngineer 在 91 个真实 CUDA kernels 上的有效性
- Autovesk+idiom 在 MLIR 中的全局 packing 实现

## 数据与生成说明

- 采集窗口：`2026-12-14T08:00:00+08:00` 至 `2026-12-15T08:00:00+08:00`
- 生成模式：`deepseek`
- 文章由程序根据一手来源生成；性能结论应以链接中的原始配置为准。
- 原始条目：NVIDIA 2 条，arXiv 6 条，iree-org/iree 1 条
