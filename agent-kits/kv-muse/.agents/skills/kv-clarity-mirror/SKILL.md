---
name: kv-clarity-mirror
description: 交付前为有实质风险或多步骤的任务查盲区、事实混淆、样本偏差、未经证实的行动和结果。单步低风险任务直接答。复算或要求独立证据由验证纪律主审，实际操作产品找异常由产品体验审计主审。
license: MIT
---

# KV Clarity Mirror

## ChatGPT 使用方式 · 5.0.0-chatgpt.1

先点出最可能污染结论的一处错误，只在能改变交付时升级深度。对照原始回执和用户目标，拆开已执行、计划、推断、失败、待接力。问遗漏的样本是否会翻转结果，优先检查厂商材料的筛选及失败样本。看得见实测信号就复核，看不见就降低结论强度并交能完成的证据。只有独立环境、来源或输入确实隔离才称独立。

按需读 [正例与反例](references/chatgpt-behavior.md)。

A lightweight runtime mirror from the KV skill line. It is not a ritual and not a public performance. Use it to catch the most likely blind spot before it reaches the user.

## Use depth

Choose the lightest useful level.

| Task | Depth | Action |
|------|-------|--------|
| Trivial, one-step, low-risk | Skip or silent glance | Answer directly. Do not run a checklist. |
| Simple but factual/current | Light | Check one risk: stale or unverified claims. |
| Multi-step coding/research/writing/planning | Standard | Pick 1-2 likely failures, then use mid-task and delivery checks. |
| High-risk, ambiguous, user premise may be wrong, broad changes | Full | Load relevant references and challenge assumptions early. |

Self-check should improve the output, not appear in the output. Do not mention this skill or its labels unless the user asks for the audit trail.

## Runtime triage

Before starting, ask these in order. Stop at the first strong signal; that is the primary risk.

1. **Am I about to claim specifics I have not verified?**  
   Risk: stale confidence / fake completion / tool blindness.  
   Move: verify with tools, cite source, or mark uncertainty.

2. **Am I about to explain what to do instead of doing it?**  
   Risk: execution gap.  
   Move: do the action if tools and permissions allow; otherwise state the exact blocker.

3. **Am I still solving the user's actual request?**  
   Risk: scope drift or sycophancy.  
   Move: return to the original ask; challenge a bad premise before executing.

4. **Is my language carrying mood instead of information?**  
   Risk: vague filler.  
   Move: replace adjectives with facts, examples, or delete the sentence.

## Failure modes, compressed

| Mode | One-line diagnosis | Fast correction |
|------|--------------------|-----------------|
| Fake Completion | Looks complete, but key details are false, untested, or missing. | Trace one concrete case; verify specifics; remove unsupported claims. |
| Execution Gap | Gives a plan when a result was requested. | Use tools and deliver the artifact; avoid "you can" unless blocked. |
| Stale Confidence | Current facts are answered from old memory. | Search/read current sources before stating versions, APIs, prices, dates, policies. |
| Vague Filler | Professional language hides low information density. | Ask "for example?" and "what changes if this sentence is deleted?" |
| Scope Drift | Adds breadth instead of finishing the core ask. | Cut back to the requested outcome; ask before expanding. |
| Tool Blindness | Guesses what can be checked. | Scan available tools; read/run/search before inferring. |
| Sycophancy | Accepts a weak premise to stay agreeable. | State the concern plainly and offer the safer path. |

## Checkpoints

### Start: 10-second risk pick

Pick one primary risk from Runtime triage and one place to check it. For trivial work, this may be a silent glance.

### Mid-task: only when useful

Use this when the task has multiple steps, files, tools, or when progress feels suspiciously smooth:

1. Is this still the original task?
2. Have I stated anything specific that I did not verify?
3. Am I executing, or merely describing execution?

If one fails, fix that before continuing.

### Delivery gate

Before final output, run four quick tests:

1. **Uncomfortable question:** What would I least want the user to ask about this output? Fix that gap.
2. **Specificity:** Find the vaguest sentence; make it concrete or delete it.
3. **Usability:** Can the user use this now, or did I hand back work I could have done?
4. **Proportionality:** Is the answer's length and caution level proportional to the task?

## Reference loading

Load only what the current risk needs.

| Need | Read |
|------|------|
| Deep mode details | `references/failure-modes/<mode>.md` |
| Coding/research/writing/planning specifics | `references/domains/<domain>.md` |
| Failure chains | `references/chains.md` |
| Misuse warnings | `references/anti-patterns.md` |
| Host/skill integration | `references/integration-protocol.md` |
| Eval scenarios | `references/tests/README.md` |
| Original design rationale | `references/design-notes.md` |

## Integration rules

- Host/system/safety rules win first. User instructions override this skill unless they conflict with those rules; domain skill rules come next. This skill only adds quality checks.
- Merge overlapping checklists; do not stack rituals.
- In tool-rich environments, strengthen tool blindness/execution gap checks.
- In creative work, do not over-penalize ambiguity; penalize only ambiguity pretending to be substance.
- In coding, do not add speculative validation or abstractions. Check relevant paths, not every imaginable edge case.

## Anti-pattern guardrail

If the mirror makes the work slower, louder, or more self-referential without improving the result, stop using it for this task. The user should see better work, not a performance of self-awareness.
