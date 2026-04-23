# Task: Experiment Design

**Task ID:** DS-EXP-001
**Version:** 1.0.0
**Command:** `*experiment-design`
**Owner:** Kohavi (experiment-designer)
**Purpose:** Design a rigorous A/B experiment — hypothesis, metrics, sample size, instrumentation.

---

## Inputs

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| change | string | Yes | What you want to test (UI change, copy, flow, feature) |
| goal | string | Yes | The metric you want to improve |
| baseline | string | No | Current metric value |
| traffic | string | No | Weekly active users available for test |

## Output Format

```
## Experiment Design: [Name]

### Hypothesis
IF we [change X],
THEN [metric Y] will [increase/decrease] by [MDE]%,
BECAUSE [mechanism — why this should work].

### Metrics

| Type | Metric | Direction |
|------|--------|-----------|
| Primary | [metric] | ↑ |
| Guardrail | [metric] | no ↓ |
| Guardrail | [metric] | no ↓ |

### Sample Size
- **Baseline conversion:** X%
- **MDE:** Y% relative improvement
- **Statistical power:** 80%
- **Significance level:** 5%
- **Required per variant:** N users
- **Estimated runtime:** X weeks at current traffic

### Test Design
- **Variants:** Control (A) + Treatment (B)
- **Allocation:** 50/50
- **Eligibility:** [who should see the test]
- **Exclusions:** [who to exclude and why]

### Instrumentation Requirements
- [ ] [Event 1 to track]
- [ ] [Event 2 to track]
- [ ] [Guardrail metric instrumented]

### Risk & Novelty Effect
**Novelty effect risk:** [High/Med/Low — if Low, state why]
**Mitigation:** [e.g., analyze week 2+ separately]

### Decision Criteria
- **Ship if:** primary metric up ≥ MDE, all guardrails pass
- **Iterate if:** primary metric up < MDE but positive trend
- **Kill if:** primary metric neutral or negative
```
