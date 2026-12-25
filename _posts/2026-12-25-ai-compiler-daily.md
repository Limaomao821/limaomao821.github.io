---
layout: default
categories: [ai-compiler, daily]
title: "语言无关的 Markdown 融合 kernel 编译与 NPU 草稿树推测解码同日发布"
date: 2026-12-25
generation_mode: "deepseek"
window_since: "2026-12-24T08:00:00+08:00"
cutoff_at: "2026-12-25T08:00:00+08:00"
---

# 语言无关的 Markdown 融合 kernel 编译与 NPU 草稿树推测解码同日发布

## 今日概览

本期两条进展分别覆盖 AI 编译前端与后端运行时：MarkFuse 提出用 Markdown 数学表达式图配合声明式 JSON 硬件描述编写任意融合 kernel，将 lowering 到 MLIR、LLVM IR、汇编与 C/C++ worker runtime 的过程自动化和可插拔化；PlateauTree 则在 vllm-ascend 中实现免训练、无损的草稿树推测解码，把树构建融合为单个 Triton kernel 并在片上验证。两者共同点是压缩手写样板代码、把硬件特性吸收进编译器或运行时，从而在 Apple M4 与 Ascend 950DT 上换取加速。

## 重点变化

### 1. MarkFuse: Language-Agnostic Synthesis of Fused Kernels from Declarative Markdown Expressions

MarkFuse 是一个语言无关的 AI kernel 编译基础设施，开发者用 Markdown 数学表达式图加声明式 JSON 硬件描述编写任意融合 kernel。三级规范组合了 32 个 SIMD 原语（f16/f32/int8/int32/int64）、自定义 op 和多阶段算子图，经可插拔的内存规划、重叠调度与硬件启发式模块自动 lowering 到 async-DMA MLIR、LLVM IR、汇编、持久 C/C++ worker runtime 及 AoT/JIT 框架包装器，并暴露可扩展的 planner 与 scheduler 接口。论文在 Apple M4 上报告多阶段 workspace 占用降低 25.8%–33.3%，矩阵单元加速 3.93x–11.89x，vLLM 批量算子较 Eager 提速 2.34x、较 torch compile 提速 1.55x，单 token 延迟较 torch compile 降低 6.01x。

**为什么重要：** 它把 kernel 语义与宿主语言、编译器前端和运行时绑定解耦，自动完成 scratchpad 规划、workspace 复用、barrier 放置和 DMA/compute 调度这类易错样板工作。对编译栈而言，其可插拔的 memory-planning、overlap-scheduling 和硬件启发式模块提供了一条把新硬件特性沉淀为可复用编译策略的路径，而不再是针对单一平台重写 kernel。

**涉及层级：** `frontend`、`tensor_ir`、`optimization`、`kernel_codegen`、`hardware_backend`、`runtime`、`benchmark`

**来源：** [原始来源 1](https://arxiv.org/abs/2612.37354v2)

**事件评分：** 79.4/100

### 2. PlateauTree: Hardware-Tile-Aligned Draft-Tree Speculative Decoding on Ascend NPUs

PlateauTree 是 vllm-ascend 中免训练、无损的草稿树推测解码运行时，无需修改 vLLM scheduler。它按校准后的硬件 tile 平台对齐树预算构建 confidence-gated Comb 树，通过只读 Split-KV FAV3 注意力与单次 KV commit 消除被拒绝的 KV 写入，在片上 Unified Buffer 内完成 ragged Gated DeltaNet 树验证，并把动态 Markov 树构建融合为单个 Triton kernel，同时支持零开销 greedy（T=0）与无损 stochastic（T>0）采样及 TREE_MODE=auto 开关。在 Ascend 950DT 上，它比 RecoverSSM-Tree 快 1.16x–1.31x，并在 GDN-free 的 Muse Glimmer 1.5 30B 上带来最高 +15.7% 的端到端吞吐提升。

**为什么重要：** 该工作把草稿树的形状、验证与提交过程直接对齐到 NPU 的 tile 结构与片上内存，展示了运行时与 kernel 代码生成层面协同优化的价值：消除被拒 KV 写和降低 GDN 重放 HBM 流量能直接转化为吞吐。对 Ascend 生态而言，零 scheduler 改动与自动开关降低了推理部署方接入推测解码的成本，也为其他 NPU 平台提供了可借鉴的树构建融合模式。

**涉及层级：** `runtime`、`kernel_codegen`、`hardware_backend`、`benchmark`

**来源：** [原始来源 1](https://arxiv.org/abs/2612.40521v1)

**事件评分：** 71.7/100

## 值得继续观察

- MarkFuse 的开源情况及其 planner/scheduler 接口能否形成第三方硬件描述生态
- MarkFuse 报告的数字在 M4 之外的 GPU/NPU 平台上的可复现性
- PlateauTree 在 Ascend 950DT 以外型号及更长序列、更大 batch 下的收益变化
- PlateauTree 的 TREE_MODE=auto 门槛在混合 GDN 模型上的切换行为
- 两项工作的 Triton/MLIR lowering 路径是否与主流编译器栈（如 vLLM、torch compile）进一步集成

## 数据与生成说明

- 采集窗口：`2026-12-24T08:00:00+08:00` 至 `2026-12-25T08:00:00+08:00`
- 生成模式：`deepseek`
- 文章由程序根据一手来源生成；性能结论应以链接中的原始配置为准。
- 原始条目：arXiv 6 条
