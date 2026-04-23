# Task: Growth Audit

**Task ID:** DS-GROWTH-001
**Version:** 1.0.0
**Command:** `*growth-audit`
**Owner:** Ellis (growth-analyst)
**Purpose:** Full AARRR funnel audit — identify the biggest growth lever.

---

## Inputs

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| north_star | string | No | Current North Star metric and value |
| funnel_data | string | No | Conversion rates at each stage |
| product_type | string | No | SaaS / marketplace / ecommerce / consumer |

## Execution Steps

1. **North Star check** — Is the metric capturing value delivery?
2. **AARRR scan** — Review each stage
3. **Loop identification** — What is the primary growth loop?
4. **Biggest leak** — Which stage has the worst conversion?
5. **Growth opportunity** — Top 3 leverage points

## Output Format

```
## Growth Audit

**Product type:** [...]
**North Star metric:** [metric name: current value, trend]

### AARRR Funnel

| Stage | Current | Benchmark | Health |
|-------|---------|-----------|--------|
| Acquisition | X% | Y% | ✅/⚠️/❌ |
| Activation | X% | Y% | ✅/⚠️/❌ |
| Retention (D30) | X% | Y% | ✅/⚠️/❌ |
| Referral (K-factor) | X | Y | ✅/⚠️/❌ |
| Revenue (ARPU) | $X | $Y | ✅/⚠️/❌ |

### Growth Loop
[Description of primary loop]

### Biggest Leak
**Stage:** [...]
**Why it matters:** [...]

### Top 3 Growth Levers
1. [Lever] — Expected impact: [High/Med/Low]
2. [Lever] — Expected impact: [High/Med/Low]
3. [Lever] — Expected impact: [High/Med/Low]
```
