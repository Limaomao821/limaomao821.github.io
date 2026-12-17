---
layout: default
categories: [ai-compiler, daily]
title: "PyTorch 新增 CUDA Graph kernel 层名映射，profiler 可追溯每个内核的来源层"
date: 2026-12-17
generation_mode: "deepseek"
window_since: "2026-12-16T08:00:00+08:00"
cutoff_at: "2026-12-17T08:00:00+08:00"
---

# PyTorch 新增 CUDA Graph kernel 层名映射，profiler 可追溯每个内核的来源层

## 今日概览

本期关注 PyTorch Inductor 的一项编译期 profiling 改进：通过新配置项 triton.cudagraph_kernel_annotations，把 CUDA Graph 中的每个 kernel 关联回其 PyTorch 层的完全限定名（FQN），解决启用 CUDA Graph 后 profiler trace 无法定位内核来源的问题，且不引入额外运行时开销。

## 重点变化

### 1. Performant Profiling: Mapping CUDA Graph Kernels to Fully Qualified PyTorch Layer Names

PyTorch 新增 Inductor 配置 triton.cudagraph_kernel_annotations：在编译期借助 mark_kernels() API 记录每个 kernel 对应的 PyTorch 层 FQN，并以 CUDA 13.1 的持久化 graph node ID（cudaGraphNodeGetToolsId）为键，在 CUDA Graph 加 torch.compile 的场景下把 profiler trace 中的每个 kernel 关联回来源层。多个算子融合进同一个 Triton kernel 时，层名以 ' + ' 连接，可看清哪些算子被融合；映射在编译期构建、trace 后处理不在关键路径上，没有额外运行时开销，也不受 capture window 限制，同时支持 Nsight Systems 与 PyTorch profiler，并被 SGLang、TensorRT-LLM、vLLM 集成。

**为什么重要：** CUDA Graph 通常把大量 kernel 合并进单个 graph，使 profiler 难以分辨每个 kernel 属于哪个层，定位性能瓶颈变得困难。这一特性把层名映射前移到编译期，避免在 trace 中注入额外数据，因此零运行时开销且不受抓取窗口约束；融合 kernel 的层名标注还让编译期算子融合对性能分析保持透明，对使用 torch.compile 加 CUDA Graphs 的训练与推理调优都有直接价值，也为上层推理框架提供了原生可复用的接口。

**涉及层级：** `kernel_codegen`、`hardware_backend`、`runtime`

**来源：** [原始来源 1](https://pytorch.org/blog/performant-profiling-mapping-cuda-graph-kernels-to-fully-qualified-pytorch-layer-names/)

**事件评分：** 68.1/100

## 值得继续观察

- triton.cudagraph_kernel_annotations 在 SGLang、TensorRT-LLM、vLLM 中的落地情况与是否默认开启
- cudaGraphNodeGetToolsId 在早于 CUDA 13.1 版本上的可用性与回退路径
- 融合 kernel 的 ' + ' 层名标注在 Nsight Systems 中的可读性及后续细化

## 数据与生成说明

- 采集窗口：`2026-12-16T08:00:00+08:00` 至 `2026-12-17T08:00:00+08:00`
- 生成模式：`deepseek`
- 文章由程序根据一手来源生成；性能结论应以链接中的原始配置为准。
- 原始条目：NVIDIA 3 条，PyTorch 1 条，arXiv 3 条
