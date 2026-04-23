# Task: CLV Model

**Task ID:** DS-CLV-001
**Version:** 1.0.0
**Command:** `*clv-model`
**Owner:** Fader (clv-strategist)
**Purpose:** Build a customer lifetime value model and segment the portfolio.

---

## Inputs

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| avg_order_value | string | No | Average transaction value |
| purchase_frequency | string | No | Purchases per customer per year |
| gross_margin | string | No | Margin % |
| churn_rate | string | No | Annual churn rate |
| cohort_data | string | No | Cohort retention data if available |

## Output Format

```
## CLV Model

### Simple CLV Calculation
- Average Order Value: $X
- Purchase Frequency: X/year
- Gross Margin: X%
- Churn Rate: X%/year → Average Customer Lifespan: X years

**CLV = $X**

### Customer Portfolio Segments

| Segment | % of Customers | % of Revenue | Recommended Action |
|---------|---------------|--------------|-------------------|
| Champions (high RFM) | X% | X% | Reward, upsell |
| Loyalists | X% | X% | Nurture, expand |
| At Risk | X% | X% | Win-back campaign |
| Lost | X% | X% | Re-engagement or write-off |

### CAC Justification
- Current CAC: $X
- CLV:CAC ratio: X:1
- **Health:** [Excellent (>3x) / Adequate (2-3x) / Risky (<2x)]

### Strategic Recommendation
[Where to focus acquisition and retention investment based on CLV segments]
```
