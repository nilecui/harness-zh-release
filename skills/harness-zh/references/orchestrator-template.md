# 编排器（Orchestrator）技能模板

编排器是协调整个团队的上位技能。按执行模式提供 3 种模板：

- **模板 A：Agent 团队模式（默认）** —— 2 名及以上协作时的最优先选项
- **模板 B：子 Agent 模式（替代）** —— 不需要团队间通信时
- **模板 C：混合模式** —— 按 Phase 混合配置不同模式

---

## 模板 A：Agent 团队模式（默认 · 最优先选项）

当 2 名及以上 Agent 协作时，**最先评估的默认模式**。通过 `TeamCreate` 组建团队，利用共享任务列表与 `SendMessage` 进行协调。

### Frontmatter

```yaml
name: {domain}-orchestrator
description: "协调 {领域} Agent 团队的编排器。{初始执行关键字}。后续作业：修改 {领域} 结果、部分重跑、更新、补充、再次执行、前次结果改进请求时也必须使用此技能。"
```

### Agent 构成

| 团队成员 | Agent 类型 | 角色 | 技能 | 输出 |
|------|-------------|------|------|------|
| {teammate-1} | {自定义或内置} | {角色} | {skill} | {output-file} |
| {teammate-2} | {自定义或内置} | {角色} | {skill} | {output-file} |

### 工作流

#### Phase 0：上下文确认（支持后续作业）

根据既有产出物是否存在决定执行模式：

1. 检查 `_workspace/` 目录是否存在
2. 确定执行模式：
   - **`_workspace/` 不存在** → 初次执行。进入 Phase 1
   - **`_workspace/` 存在 + 用户请求部分修改** → 部分重跑。仅重新调用相应 Agent，仅覆写需要修改的部分
   - **`_workspace/` 存在 + 提供了新输入** → 新一次执行。将既有 `_workspace/` 移动到 `_workspace_{YYYYMMDD_HHMMSS}/` 后进入 Phase 1
3. 部分重跑时：在 Agent 提示词中包含先前产出路径，指示 Agent 读取既有结果并反映反馈

#### Phase 1：准备

1. 分析用户输入 —— {需要把握什么}
2. 在工作目录创建 `_workspace/`（初次执行时）
3. 将输入数据保存到 `_workspace/00_input/`

#### Phase 2：组建团队

1. 创建团队：
   ```
   TeamCreate(
     team_name: "{domain}-team",
     members: [
       { name: "{teammate-1}", agent_type: "{type}", model: "opus", prompt: "{角色说明及作业指示}" },
       { name: "{teammate-2}", agent_type: "{type}", model: "opus", prompt: "{角色说明及作业指示}" },
     ]
   )
   ```

2. 注册任务：
   ```
   TaskCreate(tasks: [
     { title: "{任务1}", description: "{详情}", assignee: "{teammate-1}" },
     { title: "{任务2}", description: "{详情}", assignee: "{teammate-2}" },
     { title: "{任务3}", description: "{详情}", depends_on: ["{任务1}"] },
   ])
   ```

   > 每位成员 5~6 个任务较为合适。有依赖关系的任务须通过 `depends_on` 明示。

#### Phase 3：{主要工作}

**执行方式：** 成员自行协调

成员从共享任务列表中 claim 任务并独立执行。领导者监控进度，必要时介入。

**成员间通信规则：**
- {teammate-1} 通过 SendMessage 向 {teammate-2} 传递 {某类信息}
- {teammate-2} 在任务完成时将结果保存为文件并通知领导者
- 成员需要其他成员的结果时，通过 SendMessage 请求

**产出物保存：**

| 团队成员 | 输出路径 |
|------|----------|
| {teammate-1} | `_workspace/{phase}_{teammate-1}_{artifact}.md` |
| {teammate-2} | `_workspace/{phase}_{teammate-2}_{artifact}.md` |

**领导者监控：**
- 成员进入空闲状态时自动收到通知
- 当某位成员被阻塞时，通过 SendMessage 指示或重新分配任务
- 通过 TaskGet 确认整体进度

#### Phase 4：{后续工作}

1. 等待所有成员任务完成（通过 TaskGet 确认状态）
2. 使用 Read 收集各成员的产出物
3. {整合/验证逻辑}
4. 生成最终产出物：`{output-path}/{filename}`

#### Phase 5：清理

1. 向成员发送结束请求（SendMessage）
2. 清理团队（TeamDelete）
3. 保留 `_workspace/` 目录（不删除中间产出物 —— 用于事后验证与审计追踪）
4. 向用户汇报结果摘要

> **需要重组团队时：** 若每个 Phase 需要不同的专家组合，先用 TeamDelete 清理当前团队，再用新的 TeamCreate 组建下一 Phase 的团队。前一团队的产出物保留在 `_workspace/` 中，新团队可通过 Read 访问。

### 数据流

```
[领导者] → TeamCreate → [teammate-1] ←SendMessage→ [teammate-2]
                          │                           │
                          ↓                           ↓
                    artifact-1.md              artifact-2.md
                          │                           │
                          └───────── Read ────────────┘
                                     ↓
                              [领导者：整合]
                                     ↓
                              最终产出物
```

### 错误处理

| 情形 | 策略 |
|------|------|
| 1 名成员失败/中止 | 领导者检测 → 通过 SendMessage 确认状态 → 重启或创建替代成员 |
| 过半成员失败 | 通知用户并确认是否继续 |
| 超时 | 使用目前为止收集到的部分结果，终止未完成成员 |
| 成员间数据冲突 | 标注来源后并列保留，不删除 |
| 任务状态延迟 | 领导者通过 TaskGet 确认后，手动执行 TaskUpdate |

### 测试场景

**正常流程：**
1. 用户提供 {输入} → Phase 1 分析 → Phase 2 组建团队（N 名成员 + M 个任务） → Phase 3 成员自行协调执行 → Phase 4 整合产出物 → Phase 5 清理团队
2. 预期结果：生成 `{output-path}/{filename}`

**异常流程：**
1. Phase 3 中 {teammate-2} 因错误中止 → 领导者收到空闲通知 → 通过 SendMessage 确认状态 → 尝试重启
2. 重启失败时将任务重新分配给 {teammate-1} → 使用剩余结果继续 Phase 4
3. 在最终报告中明示缺失领域

---

## 模板 B：子 Agent 模式（替代）

不需要团队间通信开销时使用。通过 `Agent` 工具直接调用，以返回值收集结果。

### Frontmatter

```yaml
name: {domain}-orchestrator
description: "协调 {领域} Agent 的编排器。{初始执行关键字}。后续作业：修改、部分重跑、更新、补充、再次执行、前次结果改进。"
```

### Agent 构成

| Agent | subagent_type | 角色 | 技能 | 输出 |
|---------|--------------|------|------|------|
| {agent-1} | {内置或自定义} | {角色} | {skill} | {output-file} |
| {agent-2} | ... | ... | ... | ... |

### 工作流

#### Phase 0：上下文确认
与模板 A 相同 —— 按 `_workspace/` 是否存在进行分支。

#### Phase 1：准备
1. 分析输入
2. 创建 `_workspace/`（初次执行时）

#### Phase 2：并行执行
在单条消息中同时调用 N 个 Agent 工具：

| Agent | 输入 | 输出 | model | run_in_background |
|---------|------|------|-------|-------------------|
| {agent-1} | {来源} | `_workspace/{phase}_{agent}_{artifact}.md` | opus | true |
| {agent-2} | {来源} | `_workspace/{phase}_{agent}_{artifact}.md` | opus | true |

#### Phase 3：整合
1. 收集每个 Agent 的返回值
2. 文件型产出物通过 Read 收集
3. 应用整合逻辑 → 最终产出物

#### Phase 4：清理
1. 保留 `_workspace/`
2. 汇报结果摘要

### 错误处理
- 单个 Agent 失败：重试 1 次。再次失败时明示缺失并继续
- 过半失败：通知用户并确认是否继续
- 超时：使用目前为止收集到的部分结果

---

## 模板 C：混合模式

不同 Phase 使用不同执行模式。须在每个 Phase 顶部明示 `**执行模式：** {团队 | 子 Agent}`。

### Frontmatter

```yaml
name: {domain}-orchestrator
description: "{领域} 编排器（混合）。{关键字}。后续作业：修改、部分重跑、更新、补充、再次执行。"
```

### 执行模式：混合

| Phase | 模式 | 原因 |
|-------|------|------|
| Phase 2（并行采集） | 子 Agent | 独立收集素材，不需要团队间通信 |
| Phase 3（共识整合） | Agent 团队 | 需要就冲突数据讨论并达成共识 |
| Phase 4（独立验证） | 子 Agent | 由 1 名 QA Agent 进行客观验证 |

### 工作流

#### Phase 2：并行素材采集
**执行模式：** 子 Agent

在单条消息中用 Agent 工具并行调用 N 个 Agent（`run_in_background: true`）。每个结果保存至 `_workspace/02_{agent}_raw.md`。

#### Phase 3：基于共识的整合
**执行模式：** Agent 团队

1. 用 `TeamCreate` 组建整合团队（editor + fact-checker + synthesizer）
2. 用 `TaskCreate` 分配任务 —— 全员通过 Read 读取 Phase 2 的 `_workspace/02_*` 文件
3. 成员通过 `SendMessage` 讨论冲突数据，达成共识方案
4. 生成最终整合稿 `_workspace/03_integrated.md`
5. 通过 `TeamDelete` 清理团队

#### Phase 4：独立验证
**执行模式：** 子 Agent

单个 QA 子 Agent 以 `_workspace/03_integrated.md` 为输入，生成验证报告。

### 混合转换规则

- 团队 → 子 Agent：必须先用 `TeamDelete` 清理团队，再调用 `Agent` 工具
- 子 Agent → 团队：将子 Agent 的文件产出以 Read 路径传递给团队成员
- 团队 → 团队：先清理前一团队，再执行新的 `TeamCreate`（每会话仅允许 1 个活跃团队）

---

## 编写原则

1. **先明示执行模式** —— 在编排器顶部明示三者之一。若为混合，则必须提供按 Phase 划分的模式表
2. **团队模式须具体写明 `TeamCreate` / `SendMessage` / `TaskCreate` 的用法**
3. **子 Agent 模式须完整明示 `Agent` 工具参数** —— `name`、`subagent_type`、`prompt`、`run_in_background`、`model`
4. **文件路径须绝对化** —— 以 `_workspace/` 为基准给出明确路径
5. **明示 Phase 之间的依赖** —— 混合模式须特别强调模式切换点
6. **错误处理须现实** —— 不要假定一切都会成功
7. **必须提供测试场景** —— 至少 1 个正常 + 1 个异常

## description 中的后续作业关键字

编排器的 description 仅凭初次执行关键字是不够的。务必包含以下后续作业表达：

- 重新执行 / 再次运行 / 更新 / 修改 / 补充
- 「{领域} 的 {部分} 仅重新……」
- 「基于前次结果」、「结果改进」
- 与领域相关的日常请求（例如发布策略 Harness 的场景：「发布」、「宣传」、「热门」等）

若缺少后续关键字，首次执行后 Harness 实际上会沦为死代码。
