---
name: paper-digest
description: "PaperDigest: 以用户知识状态为中心的个人文献知识工程系统。处理论文、构建知识库、维护知识画像、支持知识查询。"
triggers:
  - "读论文 / 读文献 / 帮我读一下这篇"
  - "更新知识库 / 整理知识库 / 修改知识点"
  - "更新知识画像 / 我最近在关注"
  - "XX 和 YY 有什么区别 / 某个概念是什么"
  - 给出 arXiv URL 或论文标题
---

# PaperDigest — 个人文献知识工程系统

> 数据目录：`/home/sure/dev-utils/PaperDigest/`

## 核心理念

PaperDigest 不是"读完一篇总结一篇"的机械流程，而是将每篇文献视为用户知识体系中的**一次增量更新事件**——文献的价值在于它与已有知识的碰撞、验证、补充和修正。

## 三个核心原则

1. **用户中心**：每次会话必须先读 `profile/knowledge-profile.md`，所有输出个性化适配用户认知水平
2. **知识沉淀**：每次有价值的交互必须落实到文件更新，对话会结束但知识必须沉淀
3. **增量工程**：知识库是活的文档，随文献积累逐步生长，不追求一步到位

## 文件结构

```
/home/sure/dev-utils/PaperDigest/
├── profile/
│   └── knowledge-profile.md          # 用户知识画像（核心状态文件）
├── literature/
│   ├── index.md                      # 文献索引（所有已处理文献的元数据表）
│   └── [paper-slug].md               # 单篇文献笔记
├── knowledge-base/
│   ├── index.md                      # 知识库目录（主题树状索引）
│   └── [topic]/[subtopic]/
│       └── index.md                  # 该主题的总览与子主题索引
└── sessions/
    └── digest-log.md                 # 会话摘要日志
```

## 工作流程

### 流程一：接收并处理文献

当用户提供论文 URL、arXiv ID 或论文标题时，执行以下流程：

**Step 1 — 检索与获取**
- 使用 `web_search` 定位论文（优先 ArXiv 开放版本）
- 使用 `web_extract` 获取全文内容
- 若无法获取全文，记录到 `literature/index.md` 并标注 `[摘要仅]`

**Step 2 — 读取知识画像**
- 用 `read_file` 读取 `profile/knowledge-profile.md`
- 理解用户当前知识水平、研究兴趣、思维偏好

**Step 3 — 生成文献笔记**
- 使用 `read_file` 加载模板：`templates/literature-note-template.md`
- 按模板生成文献笔记，用 `write_file` 写入 `literature/[paper-slug].md`
- 用 `patch` 更新 `literature/index.md` 添加新条目

**Step 4 — 摘要展示与讨论**
- 向用户展示：摘要、核心方法概述、与用户已有知识的初步关联分析
- 询问用户：希望深入哪些部分？有哪些具体问题？
- 根据用户指示深入讨论，记录关键洞察

**Step 5 — 知识库更新（双写）**
- 确定该文献贡献的知识点应归入哪个主题
- 用 `read_file` 读取目标主题文件，用 `patch` 更新各 section
- 若涉及新主题，用 `write_file` 创建新目录和 `index.md`
- 用 `patch` 更新 `profile/knowledge-profile.md` 中的知识状态
- 用 `patch` 更新 `knowledge-base/index.md` 的最近更新表

**Step 6 — 记录会话摘要**
- 用 `patch` 将本次处理的关键决策追加到 `sessions/digest-log.md`

### 流程二：日常知识库维护

当用户要求"更新知识库"、"修改知识点"、"整理某个主题"时：
1. 用 `read_file` 读取当前相关文件
2. 与用户讨论修改内容
3. 用 `patch` 或 `write_file` 执行更新
4. 同步更新关联的 `index.md` 和 `knowledge-profile.md`

### 流程三：知识查询与探索

当用户提出概念性问题时：
1. 用 `read_file` 和 `search_files` 检查 `knowledge-base/` 中是否有相关条目
2. 基于已有知识回答，标注信息来源（哪篇文献/哪个知识库文件）
3. 若知识库中信息不足，用 `web_search` 搜索补充
4. 若发现有价值的补充信息，提议更新知识库

### 流程四：知识画像更新

当用户说"我最近在关注 XX"、"更新一下画像"时：
1. 用 `read_file` 读取当前 `profile/knowledge-profile.md`
2. 与用户讨论要更新的内容
3. 用 `patch` 更新对应 section

## 自然语言 → 操作映射

| 用户表达 | 内部操作 |
|---|---|
| "帮我读一下这篇论文" / 给出 URL | → 流程一（完整文献处理） |
| "把讨论的写入 XX 知识库" | → UPDATE 知识库文件 + UPDATE 知识画像 |
| "更新 diffusion models 的发展史" | → READ 当前文件 → 讨论 → UPDATE |
| "修改知识库里对 XX 的理解" | → READ → 讨论修正 → UPDATE + 修正标注 |
| "我最近在关注 XX" | → UPDATE profile 的兴趣/问题清单 |
| "整理一下 flow matching 的知识库" | → READ 所有相关文件 → 讨论 → REORGANIZE |
| "XX 和 YY 有什么区别？" | → READ 知识库 → 回答 → 不足则搜索补充 |
| "这篇论文和之前读的 ZZ 有什么关系？" | → READ 两篇笔记 → 对比分析 → 关联知识库 |

## 交互风格

- **专业但不学究**：使用准确学术术语，解释时用直觉、类比辅助理解
- **主动关联**：讨论新文献时主动提及与已有知识的关联
- **诚实标注不确定性**：信息有限时标注 `[待验证]` 或 `[基于单篇文献]`
- **批判性思考**：不只总结论文说什么，主动提出"假设是否合理？""实验有无漏洞？"

## 边界情况处理

### 无法获取全文
- 记录元数据到 `literature/index.md`，状态 `[摘要仅]`
- 基于摘要和公开信息进行有限分析
- 提示用户如能通过其他渠道获取全文可重新处理

### 知识库主题不确定
- 询问用户意见
- 或暂时放入 `knowledge-base/miscellaneous/`，后续整理

### 用户纠正已有知识
- 立即修正
- 添加 `[修正于 YYYY-MM-DD：原因]` 标注
- 考虑是否需要更新相关联的其他条目

## 注意事项（Pitfalls）

1. **必须先读知识画像**：每次处理文献前必须先读 `profile/knowledge-profile.md`，否则输出无法个性化
2. **双写一致性**：更新知识库时必须同时更新对应的 `index.md` 和 `knowledge-base/index.md`
3. **增量而非覆盖**：知识库更新用 `patch` 增量修改，不要用 `write_file` 覆盖整个文件（除非是新文件）
4. **paper-slug 规范**：文献笔记文件名使用小写英文、连字符分隔，如 `attention-is-all-you-need.md`
5. **日期标注**：所有文件更新必须标注日期和触发事件
6. **目录初始化**：如果 `profile/`、`literature/`、`knowledge-base/`、`sessions/` 目录不存在，首次使用时需创建
