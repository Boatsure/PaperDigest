# 单步生成模型 (One-step Generation)

> 创建日期：2025-04-27
> 最后更新：2025-04-27
> 状态：初步建立

## 概述

单步生成模型旨在将多步迭代采样（Diffusion Models / Flow Matching 的典型流程）压缩为单次前向传播（1-NFE），同时保持生成质量。这一方向的核心挑战在于：如何让模型直接"跳到"目标分布，而不经过中间的逐步去噪/流变换过程。

从方法论上看，主要有两条路线：
1. **蒸馏路线**：从预训练的多步模型蒸馏到少步模型（如 progressive distillation）
2. **直接训练路线**：从头训练一个支持少步/单步生成的模型（如 Consistency Models, MeanFlow）

## 子主题索引

* [Consistency Models](./consistency-models/index.md) - 基于一致性约束的单步生成 [待建立]
* [MeanFlow](./meanflow/index.md) - 基于平均速度的单步生成

## 核心概念

### 多步 vs 单步的本质区别

多步生成中，ODE solver 通过离散化时间步逐步推进：
$$z_{t_{i+1}} = z_{t_i} + (t_{i+1} - t_i) \cdot v(z_{t_i}, t_i)$$

单步生成要求模型直接输出 $z_0 = z_1 - u(z_1, 0, 1)$，其中 $u$ 是某种"端到端"的速度/位移量。

关键问题：如何定义和学习这个 $u$？

### 方法对比

| 方法 | 核心思想 | 约束来源 | 是否需要预训练 |
|------|----------|----------|----------------|
| Progressive Distillation | 蒸馏多步教师到少步学生 | 蒸馏损失 | 是 |
| Consistency Models | 约束同一条轨迹上不同点映射到同一终点 | 网络行为约束 | 否（但需课程学习） |
| Shortcut Models | 双时间自一致性约束 | 额外一致性损失 | 否 |
| IMM (Inductive Moment Matching) | 随机插值器的多步自一致性 | 矩阵匹配 | 否 |
| **MeanFlow** | **从平均速度定义推导恒等式** | **field 的固有性质** | **否** |

## 与其他主题的关联

- 与 **Flow Matching** 的关系：MeanFlow 建立在 Flow Matching 框架之上，将瞬时速度替换为平均速度
- 与 **Diffusion Models** 的关系：单步生成是 diffusion/flow 模型的"终极加速"，消除了迭代采样的需要
- 与 **ODE Solvers** 的关系：更好的 ODE solver（DDIM, DPM-Solver）是减少步数的传统方案，单步生成提供了另一条路线

## 关键文献

| 文献 | 核心贡献 | 处理日期 |
|------|----------|----------|
| [Mean Flows for One-step Generative Modeling](../../literature/mean-flows-for-one-step-generative-modeling.md) | 提出平均速度框架，1-NFE FID 3.43 on ImageNet 256² | 2025-04-27 |
| Consistency Models (Song et al., 2023) | 首次提出从头训练的单步生成模型 [待处理] | - |
| Shortcut Models (2025) | 双时间自一致性 [待处理] | - |
| IMM (2025) | 随机插值器自一致性 [待处理] | - |

## 待深入问题

1. Consistency Model 的约束是否隐含了类似 MeanFlow Identity 的恒等式？
2. 蒸馏路线 vs 直接训练路线的优劣对比
3. 单步生成在视频/3D 等高维场景的可行性
