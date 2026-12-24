---
layout: default
categories: [ai-compiler, daily]
title: "声明式 Markdown 内核、自主 megakernel 与门控 agent 优化三线并进，LLM 推理编译提速各显其能"
date: 2026-12-23
generation_mode: "deepseek"
window_since: "2026-12-22T08:00:00+08:00"
cutoff_at: "2026-12-23T08:00:00+08:00"
---

# 声明式 Markdown 内核、自主 megakernel 与门控 agent 优化三线并进，LLM 推理编译提速各显其能

## 今日概览

2026 年 12 月 23 日的三篇工作围绕 LLM 推理的编译器与内核优化展开：MarkFuse 用 Markdown 声明式表达式图加 JSON 硬件描述生成融合 kernel，MAGOS 让自主智能体联合优化任务图、算子实现与 worker 调度并合并为单一持久化 GPU megakernel，Assay 则以 cheapest-first 门控验证流水线让 LLM agent 的优化候选在 vLLM 服务中安全落地。三条路线分别对应声明式编译、跨层自主优化与带护栏的 agent 优化循环，共同指向同一目标：在保证数值质量的前提下压榨 GPU 推理的吞吐与延迟。

## 重点变化

### 1. MarkFuse: Language-Agnostic Synthesis of Fused Kernels from Declarative Markdown Expressions

MarkFuse 让开发者以 Markdown 数学表达式图配 JSON 硬件描述声明融合 kernel：三层规范组合 32 个 SIMD 原语（f16/f32/int8/int32/int64）、自定义算子与多阶段算子图，可插拔的 memory-planning、overlap-scheduling 与 hardware-heuristics 模块自动完成内存分配、scratchpad 尺寸、workspace 复用、同步屏障与 DMA/计算调度，并 lower 到 async-DMA MLIR、LLVM IR、汇编和 C/C++ worker runtime，同时暴露可扩展的 planner/scheduler 接口而不绑定单一分配策略。在 Apple M4 上，多阶段 workspace 占用降低 25.8% 至 33.3%，矩阵单元加速 3.93x 至 11.89x，vLLM 批量算子相对 Eager 最高 2.34x、相对 torch.compile 1.55x，单 token 延迟比 torch.compile 低 6.01x，且 FP32 WikiText-2 perplexity 保持不变。

**为什么重要：** 把 kernel 语义与宿主语言、编译器前端和运行时绑定解耦，用声明式文档充当单一事实来源，同一份 Markdown 源码即可跨后端获得显著加速而不损失数值精度。这展示了“文档即编译器前端”这条显著降低融合 kernel 编写门槛的路线。

**涉及层级：** `frontend`、`tensor_ir`、`optimization`、`kernel_codegen`、`hardware_backend`、`runtime`、`benchmark`

**来源：** [原始来源 1](https://arxiv.org/abs/2612.37354v1)

**事件评分：** 81.9/100

### 2. MAGOS: An Autonomous Megakernel Agent for Jointly Optimizing Task Graphs, Operators, and Schedules

MAGOS 是一个自主智能体，从常规实现出发联合优化任务图、算子实现与 worker 调度，把计算合并为单一持久化 GPU megakernel 以消除 kernel 启动间隙。其优化框架提供可编辑的 megakernel 模板，以多处理器空闲时间估计和 warp 级 trace 定位任务内 stall 作为诊断手段，调度编辑则通过变动任务成本并对同一组已编译算子做队列基准测试完成。在三种 GPU 架构的 60 个配置上，MAGOS 相对调优后的 vLLM 与 SGLang 取得 1.02x 至 1.45x decode-step 加速，显存带宽利用率绝对提升 1.9% 至 23.6%。

**为什么重要：** 首次展示智能体能跨任务图、算子实现与调度三个层级联合优化并落地为可验证的 megakernel，为消除 kernel 启动开销、提升 decode 阶段带宽利用率提供了可复现的框架；warp 级 trace 诊断也让 stall 定位不再依赖人工经验。

**涉及层级：** `graph_ir`、`optimization`、`kernel_codegen`、`hardware_backend`、`benchmark`

**来源：** [原始来源 1](https://arxiv.org/abs/2612.36795v1)

**事件评分：** 72.3/100

### 3. Assay: Agents Propose, Code Disposes Large Gate-Guarded Autonomous Optimization of LLM Inference Throughput

Assay 是一个用 LLM agent 自主优化 LLM 推理吞吐的系统：agent 通过进化搜索提出 GPU kernel 候选，沙盒化优化 agent 修改 vLLM 引擎，而确定性代码负责全部测量与接受决策。候选经 cheapest-first 门控验证流水线筛选，各门对应已观测的失效模式（丢失编译器融合、隐藏内存预留、数值漂移、候选自身代码造成的假加速），配合 0.25% 阈值的序贯配对 A/B 测试与按预期每小时收益排序的 crash-safe、quota-aware 循环。在单卡 RTX 5090 上 vLLM 服务的 Qwen3.5-4B 吞吐达 16,366 tokens/s（1.92 倍原配置），循环自身在最初 7.9 小时确认贡献 13.3%，text loss 上升 0.002 nats/token，MMLU 与 GSM8K 精度偏差在 0.25 点内。

**为什么重要：** 它用实例说明“harness 里更快不等于引擎里更快”：一个在 harness 中快 1.10x 的 kernel 因指令形态触发驱动预留 3 GiB 显存，反而使端到端吞吐下降 55%。把创造性交给 LLM agent、把测量与接受决策交给确定性代码，并用门控流水线拦截已知失效模式，是自主优化系统能够长期无人值守运行的关键设计。

**涉及层级：** `optimization`、`kernel_codegen`、`runtime`、`benchmark`

**来源：** [原始来源 1](https://arxiv.org/abs/2612.31832v2)

**事件评分：** 60.5/100

## 值得继续观察

- MarkFuse 的可扩展 planner/scheduler 接口及向更多硬件后端的落地
- MAGOS 的可编辑 megakernel 模板与 warp 级 trace 诊断工具
- Assay 门控流水线与无人值守优化循环的长期运行结果
- agent 生成 kernel 的端到端验证与数值漂移防护方法

## 数据与生成说明

- 采集窗口：`2026-12-22T08:00:00+08:00` 至 `2026-12-23T08:00:00+08:00`
- 生成模式：`deepseek`
- 文章由程序根据一手来源生成；性能结论应以链接中的原始配置为准。
- 原始条目：arXiv 4 条
