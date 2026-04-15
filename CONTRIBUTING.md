# 贡献指南

感谢你愿意为 Harness-ZH 贡献！本项目是一个面向 Claude Code 的简体中文元技能，改进方向主要集中在：

- SKILL.md 工作流的精炼与补强
- 新的架构模式或执行模式
- 新的领域示例（如移动端、嵌入式、爬虫等）
- QA 维度或测试方法的扩展
- 文档翻译与表达优化

## 提交流程

1. **先开 Issue 讨论**。对于新功能或大改动，请先在 [Issues](../../issues) 描述动机、方案与影响，达成共识后再动手。小修小补（错字、链接修复、描述优化）可直接提 PR。
2. **Fork & Branch**。从 `main` 分支出 feature/fix 分支：
   ```
   git checkout -b feat/your-feature
   git checkout -b fix/broken-link
   git checkout -b docs/use-case-xxx
   ```
3. **遵循提交信息格式**（参考 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/v1.0.0/)）：
   ```
   feat(skill): 新增移动端 QA 域示例
   fix(orchestrator): 修正团队解散时序
   docs(use-cases): 补充爬虫场景
   refactor(qa): 精简时序一致性章节
   ```
4. **本地验证**：
   - Markdown lint：运行 `scripts/check.sh`（或手动 `markdownlint **/*.md`）
   - 韩文残留检查：`grep -r '[가-힣]' skills/` 应返回空
   - Skill 自测：在 Claude Code 中触发 skill，确认描述被正确命中
5. **PR 模板**：提交 PR 时请完整填写 `.github/PULL_REQUEST_TEMPLATE.md`。

## 内容规范

### SKILL.md 与 references/
- 使用**简体中文**为主要语言，英文技术术语保留括注（如 `渐进披露（Progressive Disclosure）`）。
- 所有代码块、路径、工具名（`TeamCreate`、`SendMessage` 等）保持英文原样。
- 每份 reference 保持**单一职责**：新增内容若不属于任何现有 reference，应讨论是否独立成文。
- 遵循 **Progressive Disclosure**：SKILL.md 只做骨架与指针，细节放到 references/。

### 提交 PR 前自检清单
- [ ] 文件内无韩文残留（frontmatter 触发字符串除外——本版本已全部中文化）
- [ ] Phase 编号未被打乱
- [ ] 新增章节已在 SKILL.md 或其他文档中添加指针
- [ ] CHANGELOG.md 的 `[Unreleased]` 小节已记录本次改动
- [ ] 若改动影响触发行为，已在 PR 描述中声明

## 版本与发布

- 语义化版本：破坏性变更 bump major，新功能 bump minor，修正 bump patch。
- 模型策略、触发短语、Phase 结构的变化均视为**可能破坏性变更**。
- Release 流程：维护者合并 PR → 更新 CHANGELOG → 打 tag → GitHub Release。

## 代码行为准则

见 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 许可证

所有贡献将以 Apache-2.0 许可证发布。提交 PR 即视为同意。
