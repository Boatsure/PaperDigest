# 用户知识画像

> 最后更新：2025-04-27
> 更新触发：处理文献 "Mean Flows for One-step Generative Modeling"

## 研究者背景
- 身份：[博士生/研究员/...]
- 主攻方向：概率生成模型（Diffusion Model, Flow Matching）
- 辅助关注：具身智能、VLA、世界模型
- 研究阶段：[入门/中期/资深]

## 研究兴趣与思维偏好
- 理论 vs 工程：偏理论，但关注工程落地
- 关注维度：方法创新 > 实验结果 > 理论证明
- 思维模式：偏好从几何直觉出发理解数学，重视物理类比
- 学习风格：先建立全局框架，再深入细节

## 知识状态图谱

### 概率生成模型（精通）
- **Diffusion Models**
  - DDPM 前向/逆向过程推导：✅ 精通
  - Score matching 与 Langevin dynamics：✅ 熟悉
  - Classifier-free guidance：✅ 熟悉
  - 高效采样策略（DDIM, DPM-Solver）：🔄 了解原理，未深入实现
  - 连续时间 SDE 框架：✅ 熟悉
- **Flow Matching**
  - OT-CFM 基本框架：✅ 精通
  - Conditional flow matching 目标函数：✅ 精通
  - 与 diffusion 的统一视角：🔄 正在建立
  - Rectified flow：❌ 未接触
  - **平均速度 (MeanFlow)**：🔄 初步了解，待深入讨论
- **VAE 系列**
  - 标准 VAE：✅ 精通
  - VQ-VAE / VQ-GAN：✅ 熟悉
  - Latent diffusion 的 latent space 设计：✅ 熟悉

### 具身智能（入门）
- VLA 架构概览：🔄 初步了解
- World model for robotics：❌ 仅知概念
- Simulation-to-real transfer：❌ 未接触

### 基础工具（精通）
- PyTorch：✅ 精通
- 概率论与随机过程：✅ 精通
- 最优传输基础：✅ 熟悉

## 待探索问题清单
1. Flow matching 与 diffusion 在高维空间中的收敛速度对比
2. Rectified flow 的实际加速效果与理论保证
3. VLA 中 action tokenization 的主流方案对比
4. MeanFlow Identity 与 Consistency Model 约束的本质联系
5. JVP 计算在高维 latent space 中的训练开销

## 已处理文献索引
| 日期 | 文献 | 主要贡献 | 关联知识库 |
|------|------|----------|------------|
| 2025-04-23 | Flow Matching for Generative Modeling | 提出 OT-CFM 框架 | generative-models/flow-matching |
| 2025-04-27 | Mean Flows for One-step Generative Modeling | 提出平均速度框架，1-NFE FID 3.43 | generative-models/one-step-generation |
