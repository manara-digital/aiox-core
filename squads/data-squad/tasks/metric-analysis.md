# Task: Metric Analysis

**Task ID:** DS-ANALYTICS-001
**Version:** 1.0.0
**Command:** `*metric-analysis`
**Owner:** Kaushik (analytics-oracle)
**Purpose:** Analyze a metric with segmentation and context, produce an actionable insight.

---

## Inputs

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| metric | string | Yes | The metric to analyze |
| value | string | Yes | Current value and period |
| context | string | No | Historical baseline, comparison period |
| available_segments | string | No | How the data can be sliced |

## Output Format

```
## Metric Analysis: [Metric Name]

**Period:** [...]
**Value:** [current vs. prior period]
**Change:** [+/-X%]

### Context
[What does this change mean in context? vs. baseline, vs. benchmark]

### Segmentation

| Segment | Value | vs. Prior | Insight |
|---------|-------|-----------|---------|
| [Seg 1] | | | |
| [Seg 2] | | | |

### Primary Finding
[One clear sentence: what is happening]

### Root Cause Hypothesis
[Most likely reason — be specific]

### Recommended Action
**Therefore, we should:** [specific, actionable recommendation]
**Owner:** [who should act]
**By when:** [suggested timeline]

### Companion Metrics to Watch
- [Metric 1]: to confirm hypothesis
- [Metric 2]: to avoid breaking something else
```
