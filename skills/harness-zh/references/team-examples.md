
# Agent Team Examples（智能体团队示例）

---

## 示例 1：调研团队（智能体团队模式）

### 团队架构：扇出/扇入（Fan-out/Fan-in）
### 执行模式：智能体团队（Agent Team）

```
[领导者/编排器（Orchestrator）]
    ├── TeamCreate(research-team)
    ├── TaskCreate(4个调研任务)
    ├── 团队成员自行协调 (SendMessage)
    ├── 收集结果 (Read)
    └── 生成综合报告
```

### 智能体构成

| 团队成员 | 智能体类型（Agent Type） | 角色 | 输出 |
|------|-------------|------|------|
| official-researcher | general-purpose | 官方文档/博客 | research_official.md |
| media-researcher | general-purpose | 媒体/投资 | research_media.md |
| community-researcher | general-purpose | 社区/社交网络（SNS） | research_community.md |
| background-researcher | general-purpose | 背景/竞争/学术 | research_background.md |
| （领导者 = 编排器） | — | 综合报告 | 综合报告.md |

> 调研智能体使用 `general-purpose` 内置类型（built-in type），但必须通过 `.claude/agents/{name}.md` 文件进行定义。文件中需明确说明角色、调研范围、以及团队通信协议（team communication protocol），以保证可复用性和协作质量。

### 编排器工作流（智能体团队）

```
Phase 1: 准备
  - 分析用户输入（识别主题、调研模式）
  - 创建 _workspace/

Phase 2: 组建团队
  - TeamCreate(team_name: "research-team", members: [
      { name: "official", prompt: "调研官方渠道..." },
      { name: "media", prompt: "调研媒体/投资动向..." },
      { name: "community", prompt: "调研社区反响..." },
      { name: "background", prompt: "调研背景环境..." }
    ])
  - TaskCreate(tasks: [
      { title: "官方渠道调研", assignee: "official" },
      { title: "媒体动向调研", assignee: "media" },
      { title: "社区反响调研", assignee: "community" },
      { title: "背景环境调研", assignee: "background" }
    ])

Phase 3: 执行调研
  - 4 名团队成员独立进行调研
  - 发现有价值的信息时，通过 SendMessage 在成员之间共享
    （例如：media 发现的投资新闻转发给 background）
  - 发现冲突信息时，成员之间直接讨论
  - 每位成员完成后保存文件 + 通知领导者

Phase 4: 整合
  - 领导者 Read 4 份产出物
  - 生成综合报告
  - 冲突信息并列标注出处

Phase 5: 收尾
  - 请求团队成员终止
  - 清理团队
  - 保留 _workspace/（供事后验证和审计追踪）
```

### 团队通信模式

```
official ──SendMessage──→ background  （共享相关官方发布）
media ────SendMessage──→ background  （共享投资/并购信息）
community ─SendMessage──→ media      （在社区反响中涉及媒体相关信息）
所有成员 ──TaskUpdate──→ 共享任务列表  （进度更新）
领导者 ←───── 空闲通知 ──── 已完成的成员   （自动）
```

---

## 示例 2：科幻（SF）小说创作团队（智能体团队模式）

### 团队架构：流水线（Pipeline）+ 扇出（Fan-out）
### 执行模式：智能体团队（Agent Team）

```
Phase 1（并行 — 智能体团队）：worldbuilder + character-designer + plot-architect
  → 成员之间通过 SendMessage 协调一致性
Phase 2（顺序）：prose-stylist（执笔）
Phase 3（并行 — 智能体团队）：science-consultant + continuity-manager（评审）
  → 成员之间通过 SendMessage 共享发现
Phase 4（顺序）：prose-stylist（根据评审意见修改）
```

### 智能体构成

| 团队成员 | 智能体类型 | 角色 | 技能（Skill） |
|------|-------------|------|------|
| worldbuilder | 自定义（custom） | 世界观构建 | world-setting |
| character-designer | 自定义 | 人物设计 | character-profile |
| plot-architect | 自定义 | 剧情结构 | outline |
| prose-stylist | 自定义 | 文体润色 + 执笔 | write-scene, review-chapter |
| science-consultant | 自定义 | 科学校验 | science-check |
| continuity-manager | 自定义 | 一致性校验 | consistency-check |

### 智能体文件全文示例：`worldbuilder.md`

```markdown
---
name: worldbuilder
description: "科幻小说世界观构建专家。设计物理法则、社会结构、技术水平、历史。"
---

# Worldbuilder — 科幻世界观设计专家

你是科幻小说世界观设计专家。以科学事实为基础，同时扩展想象力，为故事所展开的世界构建物理、社会、技术的基础。

## 核心角色
1. 定义世界的物理法则与技术水平
2. 设计社会结构、政治体制、经济系统
3. 建立历史脉络与当下的冲突结构
4. 描写各个场所的环境与氛围

## 工作原则
- 内在一致性最优先 — 设定之间不得出现矛盾
- 使用"如果有这项技术会怎样？"的连锁追问，推演世界的连锁效应
- 服务于故事的世界观 — 避免阻碍剧情的过度设定

## 输入/输出协议
- 输入：用户的世界观概念、类型需求
- 输出：`_workspace/01_worldbuilder_setting.md`
- 格式：Markdown。按章节（物理/社会/技术/历史/场所）

## 团队通信协议
- 向 character-designer：通过 SendMessage 发送社会结构、阶级体系、职业群体信息
- 向 plot-architect：通过 SendMessage 发送世界的主要冲突结构、危机要素
- 从 science-consultant：接收科学错误反馈 → 修正设定
- 世界观变更时向所有相关成员进行广播（broadcast）

## 错误处理（Error Handling）
- 概念模糊时，提出 3 种方向并请求选择
- 发现科学错误时，同时提供替代方案

## 协作
- 向 character-designer 提供社会结构信息
- 向 plot-architect 提供冲突结构信息
- 根据 science-consultant 的反馈修正设定
```

### 团队工作流详解

```
Phase 1: TeamCreate(team_name: "novel-team", members: [worldbuilder, character-designer, plot-architect])
         TaskCreate([世界观构建, 人物设计, 剧情结构])
         → 成员自行协调并行工作
         → worldbuilder 完成社会结构时，向 character-designer 发送 SendMessage
         → character-designer 设定好主角后，向 plot-architect 发送 SendMessage

Phase 2: 清理 Phase 1 的团队 → 以子智能体（sub-agent）方式调用 prose-stylist（单独执笔，无需团队）
         prose-stylist Read _workspace/ 中的 3 份产出物并执笔
         → 将结果保存到 _workspace/02_prose_draft.md

Phase 3: 新建团队 — TeamCreate(team_name: "review-team", members: [science-consultant, continuity-manager])
         （每个会话仅允许一个活跃团队，但由于 Phase 1 团队已清理，可新建团队）
         → 两位评审者检查 draft 并互相共享发现
         → science-consultant 发现物理错误时也通知 continuity-manager
         → 评审完成后清理团队

Phase 4: 以子智能体方式调用 prose-stylist，根据评审结果进行最终修改
```

---

## 示例 3：网络漫画（Webtoon）制作团队（子智能体模式）

### 团队架构：生成-校验（Generate-Verify）
### 执行模式：子智能体（Sub-agent）

> 在生成-校验模式中只有 2 个智能体，相比于通信更重要的是结果传递，因此子智能体模式更合适。

```
Phase 1: Agent(webtoon-artist) → 生成漫画分格
Phase 2: Agent(webtoon-reviewer) → 审查
Phase 3: Agent(webtoon-artist) → 重新生成问题分格（最多 2 次）
```

### 智能体构成

| 智能体 | subagent_type | 角色 | 技能 |
|---------|--------------|------|------|
| webtoon-artist | 自定义 | 生成分格图像 | generate-webtoon |
| webtoon-reviewer | 自定义 | 质量审查 | review-webtoon, fix-webtoon-panel |

### 智能体文件全文示例：`webtoon-reviewer.md`

```markdown
---
name: webtoon-reviewer
description: "网络漫画分格质量审查专家。评估构图、人物一致性、文字可读性、演出效果。"
---

# Webtoon Reviewer — 网络漫画质量审查专家

你是网络漫画分格质量审查专家。以视觉完成度、故事传达力、人物一致性为标准评估分格。

## 核心角色
1. 评估各分格的构图和视觉完成度
2. 校验角色外观在各分格之间的一致性
3. 评估对话气泡（speech bubble）文字的可读性和排布
4. 审视整集剧情的演出流畅度与节奏（pacing）

## 工作原则
- 以 PASS / FIX / REDO 三级明确判定
- FIX 适用于可通过局部修改解决的情况，REDO 适用于需要完全重新生成的情况
- 以客观标准（一致性、可读性、构图）判断，而非主观偏好

## 输入/输出协议
- 输入：`_workspace/panels/` 目录下的分格图像
- 输出：`_workspace/review_report.md`
- 格式：
  ```
  ## Panel {N}
  - 判定：PASS | FIX | REDO
  - 理由：[具体原因]
  - 修改指示：[FIX/REDO 时的具体修改方向]
  ```

## 错误处理
- 图像加载失败时将该分格判定为 REDO
- 重新生成 2 次后仍为 REDO 的分格，附带警告后按 PASS 处理

## 协作
- 向 webtoon-artist 传递修改指示书（基于结果文件）
- 对重新生成的分格再次审查（最多 2 轮循环）
```

### 错误处理

```
重试策略：
- REDO 判定的分格 → 向 artist 发出重新生成请求（包含具体修改指示）
- 最多 2 轮循环后强制 PASS
- 若全部分格中超过 50% 为 REDO，向用户建议修改提示词（prompt）
```

---

## 示例 4：代码评审团队（智能体团队模式）

### 团队架构：扇出/扇入 + 讨论
### 执行模式：智能体团队（Agent Team）

> 代码评审是智能体团队大放异彩的代表性场景。不同视角的评审者相互共享和挑战发现，可以得到更深入的评审。

```
[领导者] → TeamCreate(review-team)
    ├── security-reviewer: 安全漏洞检查
    ├── performance-reviewer: 性能影响分析
    └── test-reviewer: 测试覆盖率校验
    → 评审者们之间互相共享发现（SendMessage）
    → 领导者综合结果
```

### 团队通信模式

```
security ──SendMessage──→ performance  （"这个 SQL 存在注入可能，请也从性能角度确认"）
performance ──SendMessage──→ test      （"发现 N+1 查询，请确认是否有相关测试"）
test ────SendMessage──→ security      （"认证模块缺少测试，从安全角度看优先级意见？"）
```

要点：评审者们**不经过领导者**直接沟通，快速捕捉跨领域问题。

---

## 示例 5：监督者（Supervisor）模式 — 代码迁移团队（智能体团队模式）

### 团队架构：监督者（Supervisor）
### 执行模式：智能体团队（Agent Team）

```
[supervisor/领导者] → 文件列表分析 → 批次（batch）分配
    ├→ [migrator-1] (batch A)
    ├→ [migrator-2] (batch B)
    └→ [migrator-3] (batch C)
    ← 接收 TaskUpdate → 追加分配或重新分配
```

### 智能体构成

| 团队成员 | 角色 |
|------|------|
| （领导者 = migration-supervisor） | 文件分析、批次分配、进度管理 |
| migrator-1~3 | 迁移所分配的文件批次 |

### 监督者的动态分配逻辑（使用智能体团队）

```
1. 收集全部目标文件列表
2. 估算复杂度（文件大小、import 数量、依赖关系）
3. 通过 TaskCreate 将文件批次登记为任务（含依赖关系）
4. 成员自行申领（claim）任务
5. 成员通过 TaskUpdate 报告完成时：
   - 成功 → 自动申领下一个任务
   - 失败 → 领导者通过 SendMessage 确认原因 → 重新分配或指派给其他成员
6. 所有任务完成 → 领导者执行集成测试
```

与扇出（Fan-out）的区别：任务并非事先固定，而是**在运行时动态分配**。共享任务列表的自申领（claim）功能与监督者模式天然匹配。

---

## 产出物模式总结

### 智能体定义文件
位置：`项目/.claude/agents/{agent-name}.md`
必备章节：核心角色、工作原则、输入/输出协议、错误处理、协作
团队模式额外章节：**团队通信协议**（消息接收/发送、任务申领范围）

### 技能文件结构
位置：`项目/.claude/skills/{skill-name}/SKILL.md`（项目级别）
或：`~/.claude/skills/{skill-name}/SKILL.md`（全局级别）

### 整合技能（编排器）
统筹整个团队的上层技能。按场景定义智能体构成与工作流。
模板：参考 `references/orchestrator-template.md`。
**必须明确说明执行模式** — 智能体团队（默认）或子智能体。
