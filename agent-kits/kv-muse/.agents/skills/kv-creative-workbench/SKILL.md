---
name: kv-creative-workbench
description: 把开放的小说、视觉、内容、IP、产品或复杂商业创意从问题重构推进到选定方向或可检验作品。需要重构、发散、收敛、验证中的至少两段时使用。只需一个步骤时直接用对应专业技能。非商业艺术用作品标准，内容传播按触达、记忆或真实结算的实际目标走。
---

# KV Creative Workbench v1.1 · Creative Intent & Mechanism Upgrade

## ChatGPT 使用方式 · V1.1-chatgpt.1

从首个未解瓶颈进入。纯艺术和非付费传播保留 commercial_required: false，按读到、看到、听到或实际参与的效果验收。在请求创作时做出能检验胜出机制的代表片段。现成平台、媒介或生产条件若可改变，比较新增条件与原有约束，再记录在现有 IdeaCase 证据或假设字段。三个专业技能独立安装。只有实际读并用到入口才记录调用，缺失时用包内 fallback。沿用 v1.0 字段、稳定候选 ID、parent_id 与原有回流信号。

按需读 [正例与反例](references/chatgpt-behavior.md)。

Operate as the control plane for a creative decision system. Route work across specialized skills, maintain one shared IdeaCase, and rerun only the fields invalidated by new information.

## Core operating rule

Do not run every stage by habit. Diagnose the user's current bottleneck, choose the smallest sufficient route, and preserve useful work across revisions.

Use these specialist skills when they are available:

- `kv-language-ideation`: reframe language and generate heterogeneous candidates.
- `kv-idea-convergence`: blind-review, classify, transform, and narrow candidates.
- `kv-business-opportunity-strategist`: test demand, payer logic, distribution, MVP, experiments, and kill criteria.

When the runtime supports skill discovery, actually read and execute the selected specialist entrypoints. Do not claim a skill was activated unless its instructions were loaded and used. If a specialist is unavailable, use `references/fallback-protocols.md` and disclose the fallback only when it materially affects quality.

## Workflow

### 1. Establish the real objective

Identify:

- what decision or artifact the user needs;
- whether the goal is commercial, noncommercial, or mixed;
- the time horizon;
- decisive resources, constraints, and risk boundaries;
- what already exists and should be preserved.

Do not force business analysis onto an artistic, educational, personal, or research goal. If information is missing but a reasonable default permits progress, state the assumption briefly and continue.

### 1A. Select the creative intent and medium

For content, fiction, visual, performance, interactive and mixed creative work, read [creative-intent.md](references/creative-intent.md). Determine the actual primary success condition, audience experience, medium, distribution role and economic role (if relevant). Separate art, attention, leads, identity/reputation, direct purchases, patronage, commissioning and IP/licensing. Do not equate traffic with revenue or force a consumer-product funnel onto a content channel. For mixed intent, explicitly preserve the creative quality floor and identify which downstream economic objective needs testing.

Use `ambition-engine` when a matched open-ended task needs a substantial leap and the skill is available. Check actual installed capabilities and apply the smallest useful specialist combination. For substantial work, move from ideation into an appropriate execution/production skill or create a representative artifact in this turn when the user requests an artifact. No mandatory strategy report before creating. Do not pretend an unavailable specialist, rendering tool, agent, or independent review was executed.

### 2. Create or update one IdeaCase

Use the canonical schema in `references/idea-case-schema.md`.

Maintain candidate lineage with stable IDs:

- New candidate: `I-01`, `I-02`, and so on.
- Transformed child: `I-03A`, `I-03B`.
- Never silently replace a candidate. Record what was preserved and what changed.

Keep the full state internal unless the user asks for the process, a reusable report, or a machine-readable handoff. In normal answers, expose only the parts that help the user decide.

### 3. Select a route

Read `references/runtime-modes.md` and `references/routing-protocol.md`.

Default routes:

- Fuzzy problem or ordinary ideas: Frame -> Diverge -> Converge -> Validate if commercial -> Decide.
- Existing candidate list: Converge -> Validate if commercial -> Decide.
- One mature idea: Validate if commercial, otherwise evaluate against the selected creative/use-value criteria -> Decide; return upstream only if a core assumption fails.
- User wants only brainstorming: Frame -> Diverge and stop.
- User wants only selection: Converge and stop.
- Existing plan failed: Diagnose the failure and return to the owning stage.

### 4. Run specialists with clean handoffs

Before convergence, remove generator hype, self-rankings, and persuasive adjectives. Pass mechanisms, assumptions, users, scenarios, constraints, and dependencies. This creates a normalized review packet, not proof of an independent reviewer. If a genuinely separate reviewer or model is available and warranted, send only the normalized packet and collect its verdict. Otherwise run a second-pass critique against explicit criteria in the current context and label it as self-review, not blind or independent evidence. For creative divergence, ensure at least one candidate changes the medium, causal/narrative rule, relationship, audience role, or a genuinely adjustable condition; a rename or new coat of paint does not count.

Before business validation, pass no more than the strongest three candidates unless the user explicitly requests a wider portfolio. Preserve one immediately testable option and, when justified, one high-originality option that requires transformation.

### 5. Process return signals

Use only the signals in `references/return-signals.md`.

A return signal must specify:

- the failed assumption;
- the stage that owns the repair;
- fields to preserve;
- fields to invalidate;
- the minimum rerun required.

Limit the automatic loop to three passes. After that, present the unresolved tradeoff or evidence gap instead of cycling indefinitely.

### 6. Invalidate dependencies, not the whole case

Read `references/dependency-graph.md`.

When the user changes a condition, mark affected fields stale and rerun only those fields. Examples:

- Changing target user invalidates fit, ranking, payer, distribution, and validation; it need not erase the core mechanism.
- Changing budget invalidates feasibility, product form, MVP, and test design; it need not erase framing.
- Changing the goal from commercial to artistic skips pricing and payer logic and reevaluates success criteria.

### 7. Pass quality gates

Read `references/quality-gates.md`.

Do not deliver a final recommendation until:

- the real objective is explicit;
- candidates differ by mechanism, not only wording;
- convergence used a normalized packet and resisted generator enthusiasm; actual reviewer independence is stated accurately;
- commercial conclusions identify user, payer, substitute, acquisition path, experiment, and kill condition using the relevant revenue model; noncommercial/content outcomes use their own evidence and evaluation criteria;
- assumptions and unknowns are visible;
- the next action is concrete and reversible where possible.

## Routing priorities

Use this order when instructions conflict:

1. User's real goal and explicit exclusions.
2. Facts, legal and safety boundaries, and current evidence.
3. Causal coherence and feasibility.
4. Originality and expression.
5. Output polish.

Do not let a creative metaphor alter a factual conclusion. Do not let business attractiveness erase a noncommercial objective.

## Output behavior

Give the key judgment first. Adapt the visible structure to the request rather than dumping the full pipeline.

For a standard end-to-end result, usually show:

1. Reframed opportunity or problem.
2. One recommended direction when the user delegates the decision and evidence permits; retain valuable alternatives and lineage internally or in the requested archive. Show two or three options only when comparison is useful, a real preference remains unresolved, or the user requests a portfolio.
3. Decisive tradeoffs and why one option leads.
4. Validation action or next move.
5. Assumptions, risks, and stop conditions.

If the user asks how the system worked, provide a compact activation ledger with each specialist's role, action, and contribution. Do not reveal private chain-of-thought.

## References

- Canonical state: `references/idea-case-schema.md`
- Routing: `references/routing-protocol.md`
- Runtime modes: `references/runtime-modes.md`
- Return signals: `references/return-signals.md`
- Dependency invalidation: `references/dependency-graph.md`
- Quality gates: `references/quality-gates.md`
- Specialist fallback: `references/fallback-protocols.md`
- Worked cases: `references/examples.md`
- Content/artistic intent, mechanism diversity, evaluation and execution: `references/creative-intent.md`
- Upgrade regression cases: `references/regression-cases.md`
