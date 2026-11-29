# KV Skills for Muse

这套接入包包含 12 项升级版技能，含 Ambition Engine V4 和 KV Creative Workbench v1.1。适合在 Muse 主聊按意图调用，由能访问项目文件的侧聊执行和验收。技能内容与 `SOURCE-REVISION.txt` 对应，主聊入口针对 GitHub 取用。

## 在 Muse 主聊接入

从指定提交打开 [Muse-KV-Main.md](Muse-KV-Main.md)，按其中规则保存主聊入口。执行任务时按需要读取 `.agents/skills/<技能名>/SKILL.md` 和对应引用文件。若当前环境只有网页读取能力，可以使用同一提交上的文件运行文本工作流，并报告实际的读取和持久化状态。

## 在 Muse 的 Codex CLI 工作区接入

1. 将本仓库克隆到独立工作区并切换到主聊交给你的确切提交。
2. 进入 `agent-kits/kv-muse`。如环境提供 `sha256sum`，执行 `sha256sum -c SHA256SUMS`。
3. 在当前目录开启新 Codex 会话。检查是否识别了 `.agents/skills` 的 12 项技能，再按主聊入口的试题完成一次自然触发验收。

主聊记忆、文件读取和 CLI 技能发现分别以实际回读结果为准。现有项目、账户和外部权限按当前任务授权使用。

[技能清单与触发规则](Muse-KV-Main.md)
