# Data Squad

> Data-driven strategy from elite practitioners — Kaushik, Ellis, Murphy, Kohavi, Fader.

**Version:** 1.0.0 | **Created:** 2026-04-23 | **Inspired by:** [Xquads Data Squad](https://sowsales.com.br/xquads/squads)

## Squad Architecture

```
                    Signal (Data Director)
                    data-chief [Tier 0]
                           |
        ┌──────────┬────────┴────────┬──────────┐
        |          |                 |          |
  ┌─────┴───┐ ┌────┴─────┐  ┌───────┴──┐ ┌────┴──────┐
  |  Ellis  | | Kaushik  |  |  Murphy  | |  Kohavi   |
  |  Growth | |Analytics |  |Retention | |   Exp.    |
  | Tier 1  | |  Tier 1  |  |  Tier 1  | |  Tier 2   |
  └─────────┘ └──────────┘  └──────────┘ └───────────┘
                                  |
                           ┌──────┴──────┐
                           |    Fader    |
                           |     CLV     |
                           |   Tier 2   |
                           └────────────┘
```

## Agents

| Tier | Agent | Persona | Based On | Focus |
|------|-------|---------|----------|-------|
| 0 | data-chief | Signal | Original | Routing, synthesis, decision framing |
| 1 | growth-analyst | Ellis | Sean Ellis + Andrew Chen | North Star, growth loops, AARRR |
| 1 | analytics-oracle | Kaushik | Avinash Kaushik | Segmentation, attribution, actionable insights |
| 1 | retention-engineer | Murphy | Lincoln Murphy | Churn, health scores, expansion revenue |
| 2 | experiment-designer | Kohavi | Ron Kohavi | A/B design, statistical rigor, instrumentation |
| 2 | clv-strategist | Fader | Peter Fader | CLV modeling, RFM, customer portfolio |

## Quick Start

```
@data-squad:data-chief
```

## Key Commands

| Command | Agent | Purpose |
|---------|-------|---------|
| `*growth-audit` | growth-analyst | Full AARRR growth funnel audit |
| `*metric-analysis` | analytics-oracle | Segment + attribute + recommend |
| `*retention-analysis` | retention-engineer | Retention curve + churn diagnosis |
| `*experiment-design` | experiment-designer | Full A/B experiment design |
| `*clv-model` | clv-strategist | CLV calculation + portfolio segments |
| `*growth-sprint` | data-chief | Weekly growth sprint workflow |
| `*north-star` | growth-analyst | Define or audit North Star metric |
| `*rfm-segment` | clv-strategist | RFM segmentation + action per segment |

## When to Use

- Defining or auditing key product/business metrics
- Diagnosing growth or retention problems
- Designing product experiments and A/B tests
- Building CLV models to justify CAC
- Weekly growth sprint planning
- Attribution and analytics strategy
