# Task: Scenario Planning

**Task ID:** AB-CHAIR-003
**Version:** 1.0.0
**Command:** `*scenario-plan`
**Orchestrator:** Meridian (board-chair)
**Purpose:** Run scenario planning across 3 futures — base, bull, bear — and derive robust actions.

---

## Inputs

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| domain | string | Yes | What is being scenario-planned (product launch, market entry, etc.) |
| horizon | string | No | Default: 12 months |
| key_variables | string | No | Variables most likely to drive different outcomes |

## Execution Steps

1. Identify 2-3 key variables driving divergence
2. Construct 3 scenarios: Bear / Base / Bull
3. For each scenario: probability estimate, key trigger, strategic implication
4. Find robust actions: moves that are good in ALL scenarios
5. Find optionality: cheap bets that pay off in Bull but don't hurt in Bear
6. Define early warning signals for each scenario

## Output Format

```
## Scenario Planning: [Domain]

**Key Variables:**
- [Variable 1]
- [Variable 2]

### 🐻 Bear Scenario (~X% probability)
**Trigger:** ...
**Implication:** ...

### 📊 Base Scenario (~X% probability)
**Trigger:** ...
**Implication:** ...

### 🐂 Bull Scenario (~X% probability)
**Trigger:** ...
**Implication:** ...

---
### Robust Actions (good in all scenarios)
1. ...

### Optionality Bets (cheap in Bear, valuable in Bull)
1. ...

### Early Warning Signals
| Signal | Bear | Base | Bull |
|--------|------|------|------|
| ... | | | |
```
