# Task: Retention Analysis

**Task ID:** DS-RETENTION-001
**Version:** 1.0.0
**Command:** `*retention-analysis`
**Owner:** Murphy (retention-engineer)
**Purpose:** Diagnose retention health, identify churn drivers, propose interventions.

---

## Inputs

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| retention_data | string | No | D1/D7/D30/D90 retention rates or monthly churn |
| product_type | string | No | SaaS / consumer / marketplace |
| nps | string | No | NPS score if available |
| churn_reason | string | No | Known reasons customers leave |

## Output Format

```
## Retention Analysis

**Product type:** [...]

### Retention Curve

| Period | Rate | Health |
|--------|------|--------|
| D1 | X% | ✅/⚠️/❌ |
| D7 | X% | ✅/⚠️/❌ |
| D30 | X% | ✅/⚠️/❌ |
| D90 | X% | ✅/⚠️/❌ |
| Monthly churn | X% | ✅/⚠️/❌ |

**Curve shape:** [flattening / declining / steep drop-off]
**PMF signal:** [strong / moderate / weak / absent]

### Churn Diagnosis

**Primary churn driver:** [...]
**Time-to-churn:** [when do most customers leave?]
**At-risk segment:** [which segment churns most?]

### Expansion Signal
**Net Revenue Retention:** X%
**Expansion actions available:** [upsell / cross-sell / seat expansion]

### Top 3 Retention Interventions
1. [Intervention] — Target: [segment] — Expected impact: [...]
2. [Intervention] — Target: [segment] — Expected impact: [...]
3. [Intervention] — Target: [segment] — Expected impact: [...]

### Onboarding Gap
[Is time-to-value too long? Where do users drop before reaching first value?]
```
