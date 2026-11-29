---
name: kv-idea-convergence
description: 已经有候选时，用于选一、排序、淘汰、独立评审、保留创意核换形式、比较作品方案。也处理 CONVERGE、PRESERVE_CORE_CHANGE_FORM、REDUCE_SCOPE。按照实际目的评叙事、审美、传播、技术或商业；只需要从零发散时交给语言创意。
---

# KV Idea Convergence

## ChatGPT 使用方式 · chatgpt.1

先锁定两个到四个决定性标准。小说看选择的代价及场景承载，视觉看对象独有的材料和运动，传播看开头停留和二次转述是否源于作品本身。保留具代表性的试看片段，并剥去生成过程、自评分与说服词。只有独立上下文实际评审才称独立或盲审；同一上下文只做二次自检。条件不足但核强时优先以子 ID 换可实现的形式，并保留上一候选与依据。

按需读 [正例与反例](references/chatgpt-behavior.md)。

Manage possibility after ideation. Preserve mechanisms worth keeping, remove fantasy shells, and deliver a small portfolio that fits the user's actual goal and constraints.

## Input forms

Accept:

1. A user-provided list of ideas.
2. A candidate packet from `kv-language-ideation`.
3. An `IdeaCase v1.0` state from `kv-creative-workbench`.

If the input contains persuasive descriptions, excitement scores, or generator rankings, normalize it before review. Read `references/blind-review.md`.

## Workflow

### 1. Confirm the decision context

Identify:

- real objective;
- commercial or noncommercial success criterion;
- time horizon;
- user resources and constraints;
- risk boundary;
- required portfolio size.

Use reasonable defaults when missing. Do not request context that cannot change the selection.

### 2. Build a blind review packet

For each candidate, retain only:

- ID and lineage;
- mechanism;
- target user or actor;
- use scenario;
- value created;
- dependencies;
- key assumptions;
- evidence level;
- resource burden.

Remove names temporarily when they create halo effects. Remove claims such as "revolutionary", "high potential", or "best" unless evidence supports them.

### 3. Classify before ranking

Assign each candidate to one primary class:

- Promote: worth immediate deeper work or a small test.
- Transform: valuable core, weak current form.
- Archive: meaningful concept, poor current timing or fit.
- Reject: weak core, weak fit, or fatal flaw.

Do not force every candidate into a numeric leaderboard. Read `references/evaluation-gates.md`.

### 4. Extract the creative core

For Transform and Archive candidates, identify:

- fantasy or costly shell;
- preserved mechanism;
- preserved user outcome;
- transferable pattern;
- lower-friction form.

Use `references/creative-core.md` and `references/transformation-patterns.md`.

### 5. Test decisive dimensions

Evaluate only dimensions that can change the decision:

- user and goal fit;
- mechanism distinctiveness;
- feasibility under current resources;
- value or use intensity;
- validation convenience;
- long-term asset potential;
- fatal legal, ethical, platform, data, or dependency risk.

Do not average away fatal flaws. Do not reject an original mechanism solely because its first form is expensive.

### 6. Construct the final portfolio

Default to two or three finalists:

- one option that can be tested quickly;
- one option with the strongest differentiated core, transformed if needed;
- optionally one strategic asset or longer-horizon option.

A portfolio must serve different roles. Do not return three minor variants.

### 7. Produce return signals

When composed with the workbench:

- `EXPAND_DIVERSITY`: candidate set is structurally homogeneous.
- `REFRAME_TARGET_USER`: mechanism has value but current actor fit is weak.
- `PRESERVE_CORE_CHANGE_FORM`: valuable core, invalid product or delivery form.
- `REDUCE_SCOPE`: concept can work only after narrowing.
- `STOP_NO_OPPORTUNITY`: no candidate survives and no meaningful core can be rescued.
- `READY_FOR_DECISION`: noncommercial decision is sufficiently supported.

Pass no more than three candidates to business validation unless the user asks otherwise.

## Decision discipline

Read `references/rejection-rules.md`.

Reject directly when a candidate has two or more unresolved fatal conditions such as:

- no identifiable user or beneficiary;
- no mechanism beyond branding;
- no validation path;
- resources far beyond the user's horizon;
- dependency on inaccessible data, permissions, or distribution;
- unacceptable legal or ethical risk;
- no fit with the user's stated objective.

Before rejecting a highly original candidate, perform one transformation attempt unless the fatal condition cannot be changed without destroying the core.

## Output behavior

Give the overall judgment first. For direct use, normally show:

1. Selection logic.
2. Promote, Transform, Archive, and Reject results.
3. Final portfolio and roles.
4. Strongest recommendation or unresolved tradeoff.
5. What should be tested or validated next.

Keep rejection explanations brief. Spend detail on finalists and transformations.

## References

- Suite handoff: `references/composition-contract.md`
- Blind review: `references/blind-review.md`
- Evaluation: `references/evaluation-gates.md`
- Creative core extraction: `references/creative-core.md`
- Transformation library: `references/transformation-patterns.md`
- Rejection logic: `references/rejection-rules.md`
- Output packet: `references/output-schema.md`
- Examples: `references/examples.md`
