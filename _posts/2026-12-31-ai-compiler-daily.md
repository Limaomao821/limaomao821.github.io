---
layout: default
categories: [ai-compiler, daily]
title: "TLX 内核在 AMD MI350X 上把 MXFP4 MoE 解码 TPOT 压缩 19–61%；GhostCake 用编译器派生的 CPU 更新卸载循环状态以放大并发"
date: 2026-12-31
generation_mode: "deepseek"
window_since: "2026-12-30T08:00:00+08:00"
cutoff_at: "2026-12-31T08:00:00+08:00"
---

# TLX 内核在 AMD MI350X 上把 MXFP4 MoE 解码 TPOT 压缩 19–61%；GhostCake 用编译器派生的 CPU 更新卸载循环状态以放大并发

## 今日概览

2026 年 12 月 31 日：今日两条消息分别落在 GPU kernel 优化与 CPU/GPU 分层 serving。Meta 基于 Triton 的硬件原生扩展 TLX 重写了 8x AMD MI350X 上 Muse Spark Open (MXFP4) 解码的大部分 kernel，包括 tensor-parallel MoE 单一 persistent launch、FP8 K/V paged attention 与小 kernel 融合，使 batch size 1–64 的 TPOT 下降 19–61%、单 GPU 输出吞吐提升 1.26–2.6x 且精度无回归，代价是每 GPU 权重升至 186.5 GB、KV-cache pool 缩至 3.1M tokens。GhostCake 则面向 Sparse Delta Memory (SDM) LLM，把大型 per-request 状态卸载到 host memory，并由编译器直接从已编译 GPU kernel 派生 CPU 端 split update，在 CPU/GPU 两 tier 之间复现 bit-level 输出，消费级 GPU 上大、小模型吞吐分别提升 4.5x 与 2.2x，随机到达下 queueing goodput 达 7.55x。

## 重点变化

### 1. Faster Muse Spark Open decoding on AMD MI350X with TLX kernels

用 TLX（Meta 基于 Triton 的硬件原生扩展）编写的 kernel 替换了 stock SGLang 1.0.0 在 8x AMD MI350X 上运行 Muse Spark Open (MXFP4) 解码的大部分 GPU kernel：tensor-parallel MXFP4 MoE 专家 kernel 在单一 persistent launch 内完成量化、expert GEMM、all-gather、per-expert norm、unpooler 切片与 all-reduce；paged attention 让 FP8 K/V 经 LDS 存储并在读取后 upcast，用 split-KV plan 填满 256 CU；解码 dense GEMM 改用贴近 HBM 带宽下限的 tlx.ops.mm kernel；小 kernel 融合把 q/k norm、RoPE、FP8 KV-cache 写入与 query 合成一个 kernel，并把 o_proj 到 routing 的 11 个 launch 合成一个 persistent launch。在 batch size 1–8 时，layers 1–60 每层进一步压缩为一个 TLX decode monokernel launch。结果是 TPOT 在 batch size 1–64 下降低 19–61%，单 GPU 输出吞吐提升 1.26–2.6x，GSM8K 等基准精度无回归；代价是每 GPU 权重升至 186.5 GB（stock 87.4 GB），KV-cache pool 缩至 3.1M tokens（stock 19.2M）。

**为什么重要：** 这份工作展示了硬件原生 Triton 扩展在具体加速器上逼近带宽上限的路径：把多段小 kernel 换成 persistent launch、把 all-reduce/all-gather 内嵌进 GEMM 与 MoE kernel，并将 batch size 1–8 整层压缩为单次 launch，说明 TPOT 的收益同时来自算力利用、launch 开销削减和通信与计算重叠。它也如实披露了权衡——tensor-parallel 专家副本与 monokernel 的引用集成让权重翻倍、KV-cache pool 缩水六倍，提示此类极致优化需要重新审视内存预算。

**涉及层级：** `kernel_codegen`、`optimization`、`hardware_backend`、`runtime`、`distributed`、`benchmark`

**来源：** [原始来源 1](https://pytorch.org/blog/faster-muse-spark-open-decoding-on-amd-mi350x-with-tlx-kernels/)

**事件评分：** 75.7/100

### 2. GhostCake: Your GPU Doesn't Need the Recurrent State

GhostCake 是一个面向 Sparse Delta Memory (SDM) LLM 的 serving 系统与编译器，核心思路是把大型 per-request 状态卸载到 host memory，从而把 host 内存转化为 decode 并发：部分状态仍保留在 GPU 上，所有请求共享一个 decode step，pinned CPU 线程在 host 端 in-place 更新状态行并先于 deferred writes 返回输出依赖。其编译器直接从模型已编译的 GPU kernel 派生 CPU 端 split update，在 CPU 与 GPU 两个 tier 之间复现 bit-level 输出。在消费级 GPU 上，offloading 让较大 SDM 模型达到全 GPU 解码吞吐的 4.5x、较小模型达 2.2x；在随机到达且严格 token-latency 目标下，较大模型的 queueing goodput 达 7.55x。

**为什么重要：** GhostCake 展示了编译器如何成为 CPU/GPU 分层 serving 的使能者：不重写模型逻辑，而是从已编译的 GPU kernel 直接派生出 bit-level 等价的 CPU 更新，既降低跨 tier 移植成本，又让输出一致性验证变得简单。对状态量大、单请求 GPU 利用率低的 SDM 类模型而言，把状态更新放到 host、让 GPU 只承担共享 decode step，是一条与单纯扩大显存不同的并发扩展路径，也提示了未来编译器面向异构内存层次自动切分 kernel 的方向。

**涉及层级：** `kernel_codegen`、`hardware_backend`、`runtime`、`benchmark`

**来源：** [原始来源 1](https://arxiv.org/abs/2612.47987v1)

**事件评分：** 65.0/100

## 值得继续观察

- TLX：Meta 基于 Triton 的硬件原生扩展
- MXFP4 MoE 的 tensor-parallel persistent launch
- SDM LLM 的 CPU/GPU 分层 serving
- 从已编译 GPU kernel 派生 CPU 端 split update 的编译器

## 数据与生成说明

- 采集窗口：`2026-12-30T08:00:00+08:00` 至 `2026-12-31T08:00:00+08:00`
- 生成模式：`deepseek`
- 文章由程序根据一手来源生成；性能结论应以链接中的原始配置为准。
- 原始条目：PyTorch 1 条，arXiv 4 条
