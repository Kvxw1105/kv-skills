# Routing protocol

## Stage ownership

| Stage | Primary owner | Purpose |
|---|---|---|
| Intake | Workbench | Determine objective, route, constraints, and defaults |
| Frame | kv-language-ideation | Expose restrictive wording and create stronger questions |
| Diverge | kv-language-ideation | Generate candidates with different mechanisms |
| Converge | kv-idea-convergence | Blind-review, classify, transform, and narrow |
| Validate | kv-business-opportunity-strategist | Test demand, payer, distribution, MVP, and kill criteria |
| Decide | Workbench | Resolve tradeoffs and define the next action |

## Route selection

1. Infer whether the user lacks a direction, has many directions, or has one direction.
2. Infer the success criterion and content intent. Ask only if the missing information materially changes the route.
3. Identify the first unresolved bottleneck.
4. Start at the bottleneck, not at the beginning of the pipeline.
5. Stop when the requested outcome is achieved.

## Route table

| Situation | Route |
|---|---|
| Fuzzy phrase, conventional answers | Frame -> Diverge |
| Need end-to-end direction | Frame -> Diverge -> Converge -> Validate if commercial -> Decide |
| Many existing ideas | Converge -> optional Validate -> Decide |
| One product idea | Validate if commercial -> Decide |
| Noncommercial content or artwork | Frame/Diverge as needed -> Converge on creative quality -> prototype or execute when requested |
| Platform-native content intended to earn traffic revenue | Creative concept -> compare platform/audience fit -> verify eligible monetization and sample response |
| Strong idea, too expensive | Converge transform -> Validate |
| Real demand, weak acquisition | Validate distribution repair |
| All candidates feel similar | Return to Diverge with `EXPAND_DIVERSITY` |
| User rejects business framing | Mark `commercial_required: false`; redefine success and skip Validate |

## Activation ledger

Maintain internally:

| Skill | Role | Action performed | Contribution used | Retained |
|---|---|---|---|---|

Only count a specialist as activated after loading and applying its instructions.

For creative/content tasks, use `references/creative-intent.md`. Preserve original return signal names. The normalized packet is not independently blind if the same model has access to its generation context.
