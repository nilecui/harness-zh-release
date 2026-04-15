## 概述

一句话说明本 PR 做了什么、为什么做。

## 改动类型

- [ ] 文档（不影响功能）
- [ ] 新功能（向后兼容）
- [ ] 破坏性变更（需要用户适配）
- [ ] Bug 修复
- [ ] 性能 / 上下文优化
- [ ] 重构（无功能变化）

## 详细说明

描述具体改动，列出涉及的文件：

- `skills/harness-zh/SKILL.md` — …
- `skills/harness-zh/references/…` — …
- `docs/…` — …

## 自检清单

- [ ] 文件内无韩文残留（可用 `grep -r '[가-힣]' skills/` 验证为空）
- [ ] Phase 编号未被打乱
- [ ] 新增章节在 SKILL.md 或其他文档中已添加指针
- [ ] CHANGELOG.md 已记录本次改动
- [ ] 已阅读 [CONTRIBUTING.md](../CONTRIBUTING.md)
- [ ] 若影响触发行为，已在本 PR 描述中明确说明

## 测试证据

- [ ] 已在 Claude Code 中手动验证 skill 仍能被正确触发
- [ ] （可选）跑了 with-skill vs without-skill A/B，提交了 `evaluation/` 下的对比结果
- [ ] （可选）跑了对抗性测试变体

## 关联 Issue

Closes #
