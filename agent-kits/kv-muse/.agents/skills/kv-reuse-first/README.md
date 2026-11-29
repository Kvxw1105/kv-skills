# kv-reuse-first · 开源拿来主义工程

> **Reuse-first engineering: scout, vet, grab, and assemble open-source projects instead of hand-rolling.**
> 默认拿来、敢于直用、善于拼装。写代码前先找现成，拼装优先于重写，约束只看许可证不看道德洁癖。

---

## What it is

新手开发最常见的两个浪费：完全不敢用别人的源码，以及（反之）盲目拿了一个没验货的仓库硬上。这个 skill 把"拿来主义"做成一条可执行的工程流水线——从需求切分、开源侦察、验货判断，到拿取（装包 / vendor 摘码 / fork）、四种拼装模式，再到端到端验证和 PROVENANCE 来源登记。

它回答的核心问题只有一个：**"这个功能我到底要不要自己写？"** 默认答案是不写——先找现成的，找不到够格的再对照"造轮子门槛"决定自写。

## Core capabilities

| Layer | What it does |
|-------|-------------|
| 姿态约束 | 逐文件核实许可和其他适用权利；自用本身不授予复制或修改权；小改>大改；禁海选选型 |
| Scout 侦察 | GitHub MCP + 包管理器 + 横评搜索定位候选，生态关键词翻译 |
| Vet 验货 | 维护/社区/工程三维信号速判 + 30 分钟验毒清单（含"不维护≠不能用"等 nuance） |
| Grab 拿取 | 三档拿取成本选型，sparse-checkout 只摘子目录 + 立即做减法 |
| Assemble 拼装 | 管道式 / 服务式 / 模块式 / 借壳式四模式 + 胶水层代码骨架 |
| Prove & Record | 端到端验证 + PROVENANCE.md 来源/许可证/改动登记 |

## Usage

开始任何非 trivial 开发前（或打算自己写个轮子前），让 agent 走一遍：

```text
需求 → S0 切能力块 → S1 侦察 → S2 验货 → S3 决策 → S4 拿取 → S5 拼装 → S6 验证+登记
```

汇报固定用"拿来主义报告"格式（选择/拿取/拼装/验证/登记五行），不写长篇选型论文。

配套参考：

- `references/vetting.md` — 健康信号速查 + 安全常识 + 生态关键词翻译
- `references/assembly-patterns.md` — 四种拼装模式的胶水代码骨架

## Install

**Claude Code / ZCode / Claude.ai（SKILL.md 机制）**

将仓库放入 skills 目录即可，或经技能分发工具安装：

```bash
npx skillkit add Kvxw1105/kv-reuse-first
npx skills add Kvxw1105/kv-reuse-first
```

**OpenAI Codex**

Codex 读取 `~/.codex/skills/` 下的 SKILL.md，复制过去即生效：

```bash
mkdir -p ~/.codex/skills
cp -r kv-reuse-first ~/.codex/skills/
```

## License

MIT