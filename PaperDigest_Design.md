# PaperDigest Skill 完整设计方案

## 一、系统定位与核心理念

一句话定位：PaperDigest 是一个以用户知识状态为中心、以文献为驱动的持续性个人知识工程系统。

核心理念：系统不追求"读完一篇总结一篇"的机械流程，而是将每篇文献视为用户知识体系中的一次增量更新事件——文献的价值不仅在于其自身内容，更在于它与用户已有知识的碰撞、验证、补充和修正。

## 二、本skill所创建、维护的核心文件组织结构
```
PaperDigest/

├── profile/
│   └── knowledge-profile.md          # 用户知识画像（核心状态文件）
├── literature/
│   ├── index.md                      # 文献索引（所有已处理文献的元数据表）
│   ├── attention-is-all-you-need.md  # 单篇文献笔记
│   ├── denoising-diffusion.md
│   └── ...
├── knowledge-base/
│   ├── index.md                      # 知识库目录（主题树状索引）
│   ├── generative-models/
│   │   ├── index.md                  # 该主题的总览与子主题索引
│   │   ├── diffusion-models/
│   │   │   ├── index.md
│   │   │   ├── ddpm.md
│   │   │   ├── score-matching.md
│   │   │   └── ...
│   │   ├── flow-matching/
│   │   │   ├── index.md
│   │   │   ├── continuous-normalizing-flows.md
│   │   │   └── ...
│   │   └── ...
│   ├── embodied-ai/
│   │   ├── index.md
│   │   ├── vla/
│   │   └── world-models/
│   └── ...
└── sessions/
&#x20;   └── digest-log.md            # 会话摘要日志（可选，记录每次交互的关键决策）
```
### 设计说明：

1. profile/knowledge-profile.md：系统的"大脑"，每次会话开始时 Agent 优先读取此文件以恢复对用户的理解。

2. literature/：文献的独立档案馆，每篇文献一个文件，作为原始记录永久保存。

3. knowledge-base/：核心产出区，按主题层级组织，支持无限嵌套。每个目录下的 index.md 承担该层级的概述和子主题导航功能。

4. sessions/：可选的交互日志，用于跨会话追溯"为什么知识库被这样修改"。

## 三、核心文件模板

### 3.1 用户知识画像 (profile/knowledge-profile.md)

### 3.2 文献笔记 (literature/[paper-slug].md)

### 3.3 知识库文件 (knowledge-base/generative-models/flow-matching/index.md)

### 3.4 知识库索引 (knowledge-base/index.md)

## 四、系统提示词设计 (PaperDigest-System-Prompt.md)

## 五、命令设计（内部操作映射）

虽然用户通过自然语言交互，但 Agent 内部需要一套清晰的操作映射。以下是常见意图与操作的对应关系：

| 用户自然语言表达 | Agent 内部操作 |
| --- | --- |
| "帮我读一下这篇论文" / 给出 URL | 触发完整文献处理流程 |
|"把刚才讨论的写入 XX 知识库" | UPDATE 对应知识库文件 + UPDATE 知识画像|
|"更新一下 diffusion models 的发展史" | READ 当前文件 → 与用户讨论 → UPDATE|
|"修改知识库里对 XX 的理解" | READ 当前条目 → 与用户讨论修正 → UPDATE + 添加修正标注|
|"我最近在关注 XX，更新一下画像"|UPDATE profile/knowledge-profile.md 的兴趣/问题清单|
|"整理一下 flow matching 的知识库"|READ 所有相关文件 → 与用户讨论结构调整 → REORGANIZE|
|"XX 和 YY 有什么区别？"|READ 相关知识库条目 → 基于知识库回答 → 若不足则搜索补充|
|"这篇论文和我之前读的 ZZ 有什么关系？"|READ 两篇文献笔记 → 对比分析 → 关联到知识库|

## 六、关键设计决策总结

|决策点|设计选择|理由|
| --- | --- | ---| 
|知识画像粒度|细粒度概念级 + 兴趣偏好 + 思维模式|支撑真正的个性化，而非泛泛的领域标注
知识库层级|中等粒度主题 + 可嵌套子主题 + index.md 导航|平衡组织性与灵活性，避免过度碎片化
文献处理输出|独立笔记 + 知识库更新（双写）|笔记保真，知识库提炼，互为补充
交互流程|混合模式（自动处理 + 人工审阅讨论）|适应"用户已有一定了解，需要 Agent 挖掘细节"的典型场景
状态恢复|完全依赖文件系统（读 .md 文件）|简单可靠，无额外依赖，与 Agent 现有能力完全匹配
更新追踪|每次更新记录日期和触发事件|支持回溯"为什么知识库变成了现在这样"

## 七、未来可扩展方向（暂不实现，留出接口）

1. 定期复习提醒：基于遗忘曲线，提示用户回顾特定知识库条目

2. 知识图谱可视化：将 knowledge-base/ 的结构和关联导出为图谱格式

3. 文献推荐：基于知识画像中的"待探索问题"和"未接触"条目，主动推荐新文献

4. 多用户支持：将 profile/ 扩展为多用户架构

5. 版本控制：对知识库文件启用 git 版本管理，追踪完整演变历史