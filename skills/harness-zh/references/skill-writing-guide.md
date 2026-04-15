# 技能编写指南


用于提升 harness 生成技能（skill）质量的详细编写指南。作为 SKILL.md Phase 4 的补充参考。

---

## 目录

1. [Description 编写模式](#1-description-编写模式)
2. [正文编写风格](#2-正文编写风格)
3. [输出格式定义模式](#3-输出格式定义模式)
4. [示例编写模式](#4-示例编写模式)
5. [Progressive Disclosure（渐进式披露）模式](#5-progressive-disclosure渐进式披露模式)
6. [脚本打包（bundling）判定标准](#6-脚本打包bundling判定标准)
7. [数据模式（schema）标准](#7-数据模式schema标准)
8. [不应包含在技能中的内容](#8-不应包含在技能中的内容)

---

## 1. Description 编写模式

Description 是技能的唯一触发（trigger）机制。Claude 在 `available_skills` 列表中仅凭 name + description 来决定是否使用该技能。

### 理解触发机制

对于 Claude 用其基础工具即可轻松处理的简单任务，它倾向于不调用技能。像"帮我读这个 PDF"这样的简单请求，即使 description 写得再完美也可能无法触发。任务越复杂、越多步骤、越专业化，技能被触发的概率就越高。

### 编写原则

1. 同时描述**技能的功能**以及**具体的触发情境**
2. 明确区分相似但不应触发的边界条件
3. 措辞略带"pushy"（推动性）——以补偿 Claude 在触发判断上偏保守的倾向

### 好的示例

```yaml
description: "读取 PDF 文件、提取文本/表格、合并、拆分、旋转、水印、
  加密/解密、OCR 等所有 PDF 操作。当提到 .pdf 文件或
  需要 PDF 产出物时务必使用此技能。尤其适用于不只是
  '读取' PDF，而需要转换/编辑/分析的场景。"
```

```yaml
description: "包括列添加、公式计算、格式、图表、数据清洗在内的
  所有 Excel/CSV/TSV 电子表格操作。只要用户提到
  电子表格文件 —— 哪怕只是随口一提（如'下载文件夹里的 xlsx'）
  —— 都要使用此技能。"
```

### 不好的示例

- `"处理数据的技能"` —— 过于含糊，不清楚针对哪种文件/操作
- `"PDF 相关操作"` —— 没有列出具体动作，也未描述触发情境

---

## 2. 正文编写风格

### Why-First（先讲原因）原则

LLM 在理解原因后，即使面对边缘情况也能做出正确判断。传达上下文比强制性规则更有效。

**不好的示例：**
```markdown
ALWAYS use pdfplumber for table extraction. NEVER use PyPDF2 for tables.
```

**好的示例：**
```markdown
表格提取使用 pdfplumber。因为 PyPDF2 专注于文本提取，
无法保留表格的行/列结构。而 pdfplumber
能识别单元格边界，返回结构化数据。
```

### 泛化（generalization）原则

当从反馈或测试结果中发现问题时，不要做只适合特定示例的狭窄修正，而是应在**原理层面进行泛化**。

**过拟合（overfitting）的修正：**
```markdown
若存在 "Q4 营收" 列，则将该列转换为数字。
```

**经泛化的修正：**
```markdown
若列名中包含 "营收"、"金额"、"数量" 等暗示数值的关键词，
则将该列转换为数字类型。若转换失败，则保留原始值。
```

### 命令式（imperative）语气

不要使用"会这样"、"可以这样"之类的说法，而使用"要这样"、"应这样"的形式。技能本身是一份指令书。

### 节约上下文

上下文窗口（context window）是公共资源。对每一句话都自问其是否值得付出 token 成本：
- "Claude 是否已经知道这些内容？" → 删除
- "如果没有这段说明，Claude 会出错吗？" → 保留
- "一个具体示例是否比长篇说明更有效？" → 替换为示例

---

## 3. 输出格式定义模式

用于产出物格式很重要的技能：

```markdown
## 报告结构
严格遵循以下模板:

# [标题]
## 摘要
## 核心发现
## 建议事项
```

格式定义要简洁；若能包含实际示例会更有效。

---

## 4. 示例编写模式

示例比冗长的说明更有效：

```markdown
## 提交消息格式

**示例 1：**
输入：添加基于 JWT token 的用户认证
输出：feat(auth): 实现基于 JWT 的认证

**示例 2：**
输入：修复登录页面中密码显示按钮无法工作的 bug
输出：fix(login): 修正密码显示切换按钮的行为
```

---

## 5. Progressive Disclosure（渐进式披露）模式

### 模式 1：按领域（domain）分离

```
bigquery-skill/
├── SKILL.md (概述 + 领域选择指南)
└── references/
    ├── finance.md (营收、账单指标)
    ├── sales.md (商机、销售管道)
    └── product.md (API 使用量、功能)
```

当用户询问营收时，仅加载 finance.md。

### 模式 2：条件式详述

```markdown
# DOCX 处理

## 文档生成
使用 docx-js 创建新文档。→ 参考 [DOCX-JS.md](references/docx-js.md)。

## 文档编辑
简单编辑直接修改 XML。
**如需追踪修订**：参考 [REDLINING.md](references/redlining.md)
```

### 模式 3：大型参考（reference）文件结构

300 行以上的 reference 文件应在顶部包含目录：

```markdown
# API 参考

## 目录
1. [认证](#认证)
2. [端点列表](#端点列表)
3. [错误码](#错误码)
4. [速率限制](#速率限制)

---

## 认证
...
```

---

## 6. 脚本打包（bundling）判定标准

在测试运行中观察各个 agent 的 transcript（执行记录）。如果出现以下模式，则为打包对象：

| 信号 | 措施 |
|------|------|
| 3 次测试中有 3 次都生成相同的辅助脚本 | 打包到 `scripts/` |
| 每次都执行相同的 pip install/npm install | 在技能中明确依赖安装步骤 |
| 反复采用相同的多步骤方法 | 在技能正文中作为标准流程写出 |
| 每次都发生类似错误后采取相同的回避方案 | 在技能中记录已知问题及解决办法 |

打包好的脚本必须经过实际运行测试。

---

## 7. 数据模式（schema）标准

为保证技能间数据交换的一致性，使用标准 schema。可用于在 harness 中生成的技能的测试/评估（eval）。

### eval_metadata.json

每个测试用例（test case）的元数据：

```json
{
  "eval_id": 0,
  "eval_name": "descriptive-name-here",
  "prompt": "用户的任务提示词",
  "assertions": [
    "产出物中包含 X",
    "以 Y 格式生成了文件"
  ]
}
```

### grading.json

基于 assertion（断言）的评分结果：

```json
{
  "expectations": [
    {
      "text": "产出物中包含 '首尔'",
      "passed": true,
      "evidence": "在第 3 步确认了 '首尔地区数据提取'"
    }
  ],
  "summary": {
    "passed": 2,
    "failed": 1,
    "total": 3,
    "pass_rate": 0.67
  }
}
```

**字段名注意事项：** 必须准确使用 `text`、`passed`、`evidence`（禁止使用 `name`/`met`/`details` 等变体）。

### timing.json

执行时间/token 测量：

```json
{
  "total_tokens": 84852,
  "duration_ms": 23332,
  "total_duration_seconds": 23.3
}
```

在 sub-agent（子代理）的完成通知中，应立即保存 `total_tokens` 和 `duration_ms`。该数据仅在通知发生的时刻可访问，之后无法恢复。

---

## 8. 不应包含在技能中的内容

- README.md、CHANGELOG.md、INSTALLATION_GUIDE.md 等附加文档
- 与技能生成过程相关的元信息（测试结果、迭代历史）
- 面向用户的说明书（技能是写给 AI agent 的指令书）
- Claude 已经具备的通用常识
