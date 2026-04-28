# MeanFlow

> 创建日期：2025-04-27
> 最后更新：2025-04-27
> 状态：初步建立

## 概述

MeanFlow 是 Kaiming He 团队提出的单步生成框架，核心创新在于引入**平均速度**（average velocity）的概念，区别于 Flow Matching 中建模的瞬时速度。从平均速度的定义出发，推导出 MeanFlow Identity，以此作为训练目标。

## 核心概念

### 平均速度 vs 瞬时速度

**瞬时速度**（Flow Matching 中的 $v$）：ODE 在某一点的切线方向
$$v(z_t, t) = \mathbb{E}_{p_t(v_t|z_t)}[v_t]$$

**平均速度**（MeanFlow 中的 $u$）：从 $r$ 到 $t$ 的位移除以时间间隔
$$u(z_t, r, t) = \frac{1}{t-r} \int_r^t v(z_\tau, \tau) \, d\tau$$

直觉：$v$ 告诉你"此刻往哪走"，$u$ 告诉你"这段时间整体平均往哪走"。

### MeanFlow Identity

$$u(z_t, r, t) = v(z_t, t) - (t-r) \frac{d}{dt} u(z_t, r, t)$$

性质：
1. 从定义直接推导，不依赖神经网络
2. 自然包含一致性（一步大步 = 两步小步之和）
3. 边界条件：$r \to t$ 时 $u \to v$

### 训练

网络 $u_\theta(z_t, r, t)$ 建模平均速度，损失：
$$\mathcal{L} = \mathbb{E} \| u_\theta - \text{sg}(\tilde{v}_t - (t-r)(\tilde{v}_t \partial_z u_\theta + \partial_t u_\theta)) \|^2$$

其中 $\partial_z u_\theta$ 和 $\partial_t u_\theta$ 通过 JVP 计算。

### 1-step 采样

$$z_0 = z_1 - u_\theta(z_1, 0, 1)$$

### CFG 集成

将 CFG 编入 ground-truth field，采样时仍为 1-NFE：
$$v^{\text{cfg}} = \omega \, v(z_t, t \mid \mathbf{c}) + (1-\omega) \, v(z_t, t)$$

## 关键实验结果

- ImageNet 256×256, 1-NFE: FID 3.43（XL/2）
- ImageNet 256×256, 2-NFE: FID 2.20（XL/2+）
- 比此前 SOTA（Shortcut）提升 ~70%
- 完全从头训练，无需预训练/蒸馏/课程学习

## 关键文献

| 文献 | 核心贡献 | 处理日期 |
|------|----------|----------|
| [Mean Flows for One-step Generative Modeling](../../../literature/mean-flows-for-one-step-generative-modeling.md) | 提出平均速度框架 | 2025-04-27 |

## 待深入问题

1. JVP 计算的训练开销（$\partial_z u_\theta$ 是 4096 维）
2. 25% r≠t 比例的选择是否有理论依据
3. 与 Rectified Flow 的具体关系
4. 在视频/3D 等高维场景的可扩展性
