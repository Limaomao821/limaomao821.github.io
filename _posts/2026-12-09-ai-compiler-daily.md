---
layout: default
categories: [ai-compiler, daily]
title: "Blaze 打通六后端可移植 ML 编译，QScientist 让 agent 自动发现量化方案"
date: 2026-12-09
generation_mode: "deepseek"
window_since: "2026-12-08T08:00:00+08:00"
cutoff_at: "2026-12-09T08:00:00+08:00"
---

# Blaze 打通六后端可移植 ML 编译，QScientist 让 agent 自动发现量化方案

## 今日概览

2026 年 12 月 9 日的两条进展分别从编译基础设施和自动化搜索两个方向推进 ML 编译效率。Blaze 提出由类型化循环语言、声明式调度语言和 MLIR 编译器构成的完整栈，把普通标量循环编译到六个硬件后端，并以四阶段验证保证正确性，宣称在多种 GPU 和 CPU 上匹配或超越 torch.compile。QScientist 则把量化方案发现交给 agent，将量化与底层 GPU kernel 协同设计，在匹配精度的前提下比 MACaQ 和 NVFP4 基线更快。二者共同指向一个趋势：ML 编译正在从手工调优走向可移植、可验证且由智能体驱动的自动化。

## 重点变化

### 1. Blaze: Portable ML Compilation From Plain Loops for Humans and Agents

Blaze 是一个面向 ML 算子的可移植编译框架，提供类型化循环语言 .blz 和声明式调度语言 Lum，经 MLIR 编译器将普通标量循环和 23 种量化格式注册表降为硬件无关的 tile program，并面向 NVIDIA CUDA/PTX、AMD ROCm/HSACO、Apple Metal、Arm SME、x86-64/NEON CPU 和 Apple Neural Engine 六个原生后端生成代码。它在融合前通过 --autodiff 自动微分，基于探测硬件表调度执行流水线，配备 verify-spec、22 个 Lean 4 定理、Z3/IR 检查和 float64 shadow runs 四阶段验证，最终产出独立 C-ABI 共享库，在多种 GPU 与 CPU 上宣称匹配或超越 torch.compile（TorchInductor）等基线。

**为什么重要：** 单一循环表示跨六个硬件后端编译，意味着算子和训练循环可以一次编写、多端部署，同时四阶段验证把正确性从运行时测试前移到编译期，为把编译产物作为可信共享库分发提供了新路径。

**涉及层级：** `frontend`、`graph_ir`、`tensor_ir`、`optimization`、`kernel_codegen`、`hardware_backend`、`runtime`

**来源：** [原始来源 1](https://arxiv.org/abs/2612.13627v1)

**事件评分：** 88.8/100

### 2. Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving

QScientist 是首个全自动 agentic 框架，面向 LLM 推理服务自动发现针对具体部署的量化方案，并把量化与底层 GPU kernel 协同设计以充分利用原生硬件原语。在匹配下游精度的前提下，其发现的方案在 RTX PRO 6000 上比 SoTA 基线 MACaQ 快 1.26 倍，在 vLLM 服务的 H200 上比 NVIDIA NVFP4 快 1.23 倍，并在多个下游 benchmark 上超越现有量化方法的 Pareto 前沿。

**为什么重要：** 把量化方案搜索与 kernel 生成耦合，让部署方无需依赖通用方案或昂贵的人工协同设计，直接获得针对特定 GPU 和服务的量化配方，展示了 agent 在编译优化空间搜索中的实用价值。

**涉及层级：** `kernel_codegen`、`optimization`、`hardware_backend`、`runtime`、`benchmark`

**来源：** [原始来源 1](https://arxiv.org/abs/2612.12957v1)

**事件评分：** 72.0/100

## 值得继续观察

- Blaze 六后端可移植编译与四阶段验证
- QScientist 的量化与 kernel 协同搜索
- Agent 驱动的编译与部署优化
- 面向 LLM 服务的部署特定量化方案

## 数据与生成说明

- 采集窗口：`2026-12-08T08:00:00+08:00` 至 `2026-12-09T08:00:00+08:00`
- 生成模式：`deepseek`
- 文章由程序根据一手来源生成；性能结论应以链接中的原始配置为准。
- 原始条目：NVIDIA 4 条，arXiv 3 条
