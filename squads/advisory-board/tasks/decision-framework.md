# Task: Decision Framework

**Task ID:** AB-CHAIR-004
**Version:** 1.0.0
**Command:** `*decision-framework`
**Orchestrator:** Meridian (board-chair)
**Purpose:** Apply a structured decision framework to a hard choice. Reduces bias, surfaces assumptions.

---

## Inputs

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| decision | string | Yes | The hard choice to be made |
| options | string | No | Options already on the table |
| deadline | string | No | When must this be decided |

## Execution Steps

1. Restate the decision and confirm it's the right question
2. List all options (elicit if not provided)
3. Apply decision criteria:
   - Reversibility: easy to undo vs. one-way door?
   - Asymmetry: upside vs. downside ratio
   - Regret minimization: which choice produces least regret in 10 years?
   - Believability weight: who should you listen to most on this?
   - Optionality: which choice preserves more future options?
4. Score each option across criteria
5. Produce recommendation + recommended monitoring milestone

## Output Format

```
## Decision Framework: [Decision]

**Options:**
- Option A: ...
- Option B: ...
- Option C: ...

| Criterion | Option A | Option B | Option C |
|-----------|----------|----------|----------|
| Reversibility (↑ better) | | | |
| Asymmetry (upside/downside) | | | |
| 10-yr Regret | | | |
| Believability alignment | | | |
| Optionality preserved | | | |
| **Total** | | | |

**Recommendation:** [Option X]
**Reasoning:** [2-3 sentences]
**Monitoring milestone:** [What to check at 30/60/90 days]
```
