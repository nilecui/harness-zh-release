<p align="center">
  <strong>Harness-ZH</strong> · Claude Code Meta-Skill (Simplified Chinese)
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-2.0.0-brightgreen.svg" alt="Version">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/Claude_Code-Plugin-purple.svg" alt="Claude Code Plugin">
  <img src="https://img.shields.io/badge/Patterns-6-orange.svg" alt="Architecture Patterns">
  <img src="https://img.shields.io/badge/Lang-zh--Hans-red.svg" alt="Simplified Chinese">
</p>

# Harness-ZH · Agent Team & Skill Architect (Simplified Chinese)

**English** | [简体中文](README.md)

A **meta-skill** for [Claude Code](https://claude.com/claude-code): describe a domain or project in one sentence and Harness-ZH will automatically design a multi-agent team, generate the skills that team uses, wire up the orchestration protocol, and set up quality safeguards.

This is a **Simplified Chinese, production-grade fork** of the upstream [revfactory/harness](https://github.com/revfactory/harness), with hardened QA and testing dimensions added.

---

## ✨ Capabilities

- **8-Phase workflow (Phase 0–7)**: Audit → Domain Analysis → Architecture Design → Agent Definition → Skill Generation → Integration & Orchestration → Validation & Testing → Operations
- **6 architecture patterns**: Pipeline / Fan-out·Fan-in / Expert Pool / Producer-Reviewer / Supervisor / Hierarchical Delegation
- **3 execution modes**: Agent Teams (default) / Subagents / Hybrid
- **5-dimension QA**: integration consistency, **temporal consistency**, functional spec, design quality, code quality
- **Adversarial testing**: 4 perturbation classes (input gaps, format anomalies, contradictions, ambiguity) to surface silent failures
- **Tiered model policy**: opus by default, sonnet allowed for low-complexity structured tasks
- **Progressive Disclosure**: lean main file + on-demand references → minimal context cost

## 🚀 Install

### Option A — As a Claude Code plugin (recommended)

```shell
/plugin marketplace add nilecui/harness-zh-release
/plugin install harness-zh@harness-zh
```

### Option B — As a global skill

```shell
git clone https://github.com/nilecui/harness-zh-release.git
cp -r harness-zh/skills/harness-zh ~/.claude/skills/harness-zh
```

### Option C — Project-local install

```shell
mkdir -p .claude/skills
cp -r /path/to/harness-zh/skills/harness-zh .claude/skills/
```

## 🎯 Trigger

After install, use natural language — **no slash command required**:

```
Build a harness for this project
Design a multi-agent team for full-stack website development
Set up a harness for data pipelines
```

The skill matches both Chinese and English trigger phrases. See [`docs/USE_CASES.md`](docs/USE_CASES.md) (Chinese) for 8 ready-to-use scenarios covering deep research, full-stack development, code review, technical docs, data pipelines, marketing campaigns, webtoon production, and YouTube planning.

## 📁 Repository Layout

```
harness-zh/
├── .claude-plugin/
│   ├── plugin.json           # Claude Code plugin manifest
│   └── marketplace.json      # Marketplace entry
├── skills/
│   └── harness-zh/
│       ├── SKILL.md          # Main skill (Phase 0–7 workflow)
│       └── references/       # On-demand references (×6)
├── docs/
│   ├── QUICKSTART.md         # 5-minute walkthrough
│   ├── USE_CASES.md          # 8 scenario playbooks
│   └── ARCHITECTURE.md       # Design philosophy & extension points
├── .github/                  # Issue/PR templates + CI workflows
├── CHANGELOG.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE                   # Apache-2.0
└── README.md                 # Chinese (primary)
```

## 📊 Generated Artifacts

After running Harness-ZH in your project:

```
your-project/
├── .claude/
│   ├── agents/               # Per-role agent definitions (.md each)
│   └── skills/               # Skills the team uses
└── CLAUDE.md                 # Auto-registered trigger pointer
```

## 🔄 Differences vs Upstream

| Dimension | This fork (harness-zh v2.0.0) | Upstream revfactory/harness |
|---|---|---|
| Language | Simplified Chinese | Korean / English / Japanese |
| Skill name | `harness-zh` | `harness` |
| Model policy | opus-default, sonnet allowed | opus-only |
| QA dimensions | 5 (incl. temporal consistency) | 4 |
| Test methodology | A/B + adversarial variants | A/B only |
| Domain examples | Web + data pipeline | Next.js-centric |
| Trigger phrases | 6 classes (incl. generic agent vocabulary) | 5 classes |

Both skills have distinct names, so **they can coexist**. Pick the one matching your session language.

## 🤝 Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) (Chinese) and [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).

Pull requests welcome for:
- New architecture or execution patterns
- New QA dimensions / test methodologies
- New domain examples (mobile, embedded, crawling, etc.)
- Trigger phrase tuning
- Documentation improvements

## 📝 Changelog

See [`CHANGELOG.md`](CHANGELOG.md).

## 📜 License

[Apache License 2.0](LICENSE) — inherited from upstream [revfactory/harness](https://github.com/revfactory/harness).

## 🙏 Credits

- Upstream meta-skill design by [@revfactory](https://github.com/revfactory)
- Built on Anthropic's Claude Code
