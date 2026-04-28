# Mean Flows for One-step Generative Modeling

> Zhengyang Geng, Mingyang Deng, Xingjian Bai, J. Zico Kolter, Kaiming He (CMU + MIT)
> Tech Report, 2025
> 处理日期：2025-04-27
> 原文链接：https://arxiv.org/abs/2505.13447

## 元数据
- 领域：生成模型 / Flow Matching / 单步生成
- 关键词：average velocity, one-step generation, mean flow identity, JVP, classifier-free guidance
- 关联知识库：`knowledge-base/generative-models/one-step-generation/`

## 摘要

提出 MeanFlow 框架用于单步生成建模。核心创新是引入**平均速度**（average velocity）的概念，区别于 Flow Matching 中建模的瞬时速度（instantaneous velocity）。从平均速度的定义出发，推导出一个精确的恒等式（MeanFlow Identity）来连接平均速度和瞬时速度，以此指导网络训练。方法完全自包含，无需预训练、蒸馏或课程学习。在 ImageNet 256×256 上，1-NFE 达到 FID 3.43，比此前 SOTA 提升 ~70%。

## 方法核心

### 问题定义

Flow Matching 和 Diffusion Models 在生成时需要多步迭代采样。如何将多步压缩到单步，同时保持生成质量？

此前的方法（Consistency Models）通过在网络行为上施加一致性约束来实现，但缺乏对底层 ground-truth field 的理论刻画，训练不稳定，需要精心设计的课程学习。

### 核心思路

**从瞬时速度到平均速度：**

Flow Matching 学的是瞬时速度场 $v(z_t, t)$，即 ODE $\frac{dz}{dt} = v(z_t, t)$ 的向量场。

MeanFlow 提出学**平均速度场**：

$$u(z_t, r, t) \triangleq \frac{1}{t-r} \int_r^t v(z_\tau, \tau) \, d\tau$$

直觉：瞬时速度告诉你"此刻往哪走"，平均速度告诉你"从 r 到 t 这段时间整体平均往哪走"。

**MeanFlow Identity：**

从定义直接推导出：

$$u(z_t, r, t) = v(z_t, t) - (t-r) \frac{d}{dt} u(z_t, r, t)$$

这个恒等式的关键性质：
1. **不依赖神经网络**——它是底层 field 的固有性质
2. **自然包含一致性**：走一大步 [r,t] 与走两小步 [r,s]+[s,t] 的结果一致
3. **边界条件**：当 $r \to t$ 时，$u \to v$（平均速度退化为瞬时速度）

### 数学框架

**训练目标：**

网络 $u_\theta(z_t, r, t)$ 建模平均速度。基于 MeanFlow Identity：

$$\mathcal{L}(\theta) = \mathbb{E} \| u_\theta(z_t, r, t) - \text{sg}(u_{\text{tgt}}) \|^2$$

其中：
$$u_{\text{tgt}} = \tilde{v}_t - (t-r)\left( \tilde{v}_t \cdot \partial_z u_\theta + \partial_t u_\theta \right)$$

- $\tilde{v}_t$ 是样本条件瞬时速度（来自 Flow Matching）
- $\partial_z u_\theta$ 和 $\partial_t u_\theta$ 通过 **JVP（Jacobian-Vector Product）** 高效计算
- $\text{sg}(\cdot)$ 表示 stop gradient

**1-step 采样：**

$$z_0 = z_1 - u_\theta(z_1, 0, 1), \quad z_1 \sim \mathcal{N}(0, I)$$

一步到位。

**CFG 集成：**

将 CFG 编入 ground-truth field 而非采样时组合：
$$v^{\text{cfg}}(z_t, t \mid \mathbf{c}) \triangleq \omega \, v(z_t, t \mid \mathbf{c}) + (1-\omega) \, v(z_t, t)$$

对应的平均速度 $u^{\text{cfg}}$ 也满足 MeanFlow Identity，因此训练和采样都保持 1-NFE。

### 与已有方法的关系

| 方法 | 条件变量 | 约束来源 | 是否需要课程学习 |
|------|----------|----------|------------------|
| Consistency Models | 单时间 $t$（固定 $r=0$） | 网络行为约束 | 是 |
| Shortcut Models | 双时间 $(r,t)$ | 额外自一致性损失 | 否 |
| IMM | 双时间 $(r,t)$ | 随机插值器自一致性 | 否 |
| **MeanFlow** | **双时间 $(r,t)$** | **从定义推导的恒等式** | **否** |

MeanFlow 的核心区别：恒等式是从平均速度的**定义**自然推导的，不需要额外假设。

## 实验亮点

### ImageNet 256×256 结果

| 方法 | 参数量 | NFE | FID |
|------|--------|-----|-----|
| iCT-XL/2 | 675M | 1 | 34.24 |
| Shortcut-XL/2 | 675M | 1 | 10.60 |
| **MeanFlow-XL/2** | 676M | **1** | **3.43** |
| **MeanFlow-XL/2+** | 676M | **2** | **2.20** |
| DiT-XL/2 | 675M | 250×2 | 2.27 |
| SiT-XL/2 | 675M | 250×2 | 2.15 |

### 关键消融发现

- **r≠t 比例**：25% 最优，0%（退化为 Flow Matching）完全失败
- **JVP 正确性**：错误的 JVP 计算导致结果崩溃，证明它是核心
- **时间编码**：$(t, t-r)$ 最优，但 $(r,t)$ 和仅 $t-r$ 也有效
- **损失度量**：$p=1$（类似 Huber）最优，标准 L2 ($p=0$) 明显差
- **CFG**：$\omega=3.0$ 最优，FID 从 61.06 降到 15.53

### 可扩展性

模型从 B/2 到 XL/2，FID 从 6.17 降到 3.43，展现出良好的 scaling 行为。

## 对我的启发
> 此部分待用户-Agent 深入讨论后补充

- 该方法回答了我之前的哪个疑问：[待讨论]
- 与我正在做的工作的关联：[待讨论]
- 我认为的局限性：[待讨论]
- 值得后续追踪的引用：[待讨论]

## 待深入问题

1. JVP 计算的训练开销——$\partial_z u_\theta$ 是 4096 维的，训练时间对比如何？
2. 25% r≠t 比例的选择是否有理论依据？
3. Consistency Model 的约束是否隐含了类似的恒等式？
4. 与 Rectified Flow 的具体关系——MeanFlow 是否可以看作 Rectified Flow 的一步版本？

## 原始讨论记录
> [可选] 保留与用户讨论过程中的关键问答片段
