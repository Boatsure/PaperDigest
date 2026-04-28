# Flow Matching

> 创建日期：2025-04-23
> 最后更新：2025-04-23
> 状态：初步建立

## 概述

Flow matching 是一类基于常微分方程（ODE）的生成模型训练框架，核心思想是通过回归目标直接学习将噪声分布变换到数据分布的速度场（velocity field）。相比 diffusion models，它避免了随机微分方程（SDE）的复杂性，提供了更简洁的训练目标和更可控的采样过程。

## 子主题索引

* [连续归一化流 (CNF)](./continuous-normalizing-flows.md) - 基础框架
* [条件流匹配 (CFM)](./conditional-flow-matching.md) - 训练目标设计
* [最优传输路径](./optimal-transport-paths.md) - 路径选择策略
* [Rectified Flow](./rectified-flow.md) - 直线化流的追求

## 核心概念

### 基本思想

给定先验分布 $p_0$（通常是高斯噪声）和目标数据分布 $p_1$，学习一个时间相关的速度场 $v_t(x)$，使得由 ODE $\frac{dx}{dt} = v_t(x)$ 定义的流将 $p_0$ 变换为 $p_1$。

### 与 Diffusion Models 的关系

* **统一视角**：两者都可以在 [Flow Matching 统一框架] 下理解。Diffusion 可以视为学习 score function $\nabla_x \log p_t(x)$，而 flow matching 直接学习 velocity field $v_t(x)$。
* **关键差异**：

  * Diffusion 基于 SDE（含随机噪声），Flow matching 基于 ODE（确定性映射）
  * 训练目标：Diffusion → 噪声预测 / score matching；Flow matching → 速度场回归
  * 采样：Diffusion 需要逐步去噪；Flow matching 通过 ODE solver 一步到位（理论上）

### 数学原理

#### 条件流匹配目标

对于数据点 $x_1$，定义条件概率路径 $p_t(x|x_1)$ 和条件速度场 $u_t(x|x_1)$。Flow matching 的训练目标为：
$$\mathcal{L}*{CFM} = \mathbb{E}*{t, x_0, x_1} | v_\theta(x_t, t) - u_t(x_t|x_1) |^2$$
其中 $x_t = (1-t)x_0 + t x_1$（线性插值路径）。

#### 最优传输路径

选择 $u_t(x|x_1) = x_1 - x_0$（常数速度场），对应于最优传输中的位移插值，使得边际路径 $p_t(x)$ 的方差最小化。

### 直觉理解

想象你有一堆散乱的点（噪声），你想把它们移动到另一堆有规律的点（数据）。Flow matching 就是学习一个"速度场"——在每个位置、每个时刻，告诉你点应该往哪个方向移动、移动多快。最优传输路径就像选择最高效的搬运路线，避免点之间相互碰撞或绕远路。

### 应用场景

* **模型类型**：生成模型
* **架构位置**：替代 diffusion model 的训练框架，可与 U-Net、DiT 等 backbone 结合
* **训练阶段**：直接替换 DDPM 的训练目标
* **典型应用**：图像生成、视频生成、3D 生成、音频生成

### 代码示例

```python
# 条件流匹配的简化训练循环
for x1 in dataloader:  # x1: 数据样本
    t = torch.rand(batch_size)            # 随机时间步
    x0 = torch.randn_like(x1)             # 噪声样本
    xt = (1 - t) * x0 + t * x1            # 线性插值
    target_velocity = x1 - x0             # 目标速度场
    pred_velocity = model(xt, t)          # 模型预测
    loss = F.mse_loss(pred_velocity, target_velocity)
    loss.backward()
```
## 关键文献

|文献 | 核心贡献 | 处理日期|
|---|---|---|
|[Flow Matching for Generative Modeling](literature/Flow Matching for Generative Modeling.md) | 提出 OT-CFM 框架 | 2025-04-23
Building Normalizing Flows with Stochastic Interpolants | 随机插值器统一框架 | -

## 待深入问题
1. Flow matching 在高维空间（如 1024x1024 图像）中是否仍保持 ODE 的高效性？
2. 与 consistency model 等蒸馏方法的结合效果？
