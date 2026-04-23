# Advisory Board Squad

> Strategic counsel from elite frameworks — Ray Dalio, Charlie Munger, Peter Thiel, Reid Hoffman, Nassim Taleb.

**Version:** 1.0.0 | **Created:** 2026-04-23 | **Inspired by:** [Xquads Advisory Board](https://sowsales.com.br/xquads/squads)

## Squad Architecture

```
                    Meridian (Board Chair)
                    board-chair [Tier 0]
                            |
        ┌──────────┬─────────┴──────────┬──────────┐
        |          |                    |          |
  ┌─────┴───┐ ┌────┴────┐  ┌───────────┴──┐ ┌────┴──────┐
  |  Axiom  | | Lattice |  | Singularity  | |   Nexus   |
  | Dalio   | | Munger  |  |    Thiel     | |  Hoffman  |
  | Tier 1  | | Tier 1  |  |   Tier 1     | |  Tier 1   |
  └─────────┘ └─────────┘  └──────────────┘ └───────────┘
                                  |
                           ┌──────┴──────┐
                           |    Talus    |
                           |    Taleb    |
                           |   Tier 2   |
                           └────────────┘
```

## Agents

| Tier | Agent | Persona | Based On | Focus |
|------|-------|---------|----------|-------|
| 0 | board-chair | Meridian | Original | Facilitation, routing, synthesis |
| 1 | first-principles-advisor | Axiom | Ray Dalio / Bridgewater | Principles, radical transparency, believability |
| 1 | mental-models-master | Lattice | Charlie Munger / Berkshire | Latticework, inversion, second-order thinking |
| 1 | contrarian-strategist | Singularity | Peter Thiel / Zero to One | Contrarian bets, monopoly logic, secrets |
| 1 | network-leverage-advisor | Nexus | Reid Hoffman / Blitzscaling | Network effects, flywheels, blitzscaling |
| 2 | anti-fragile-oracle | Talus | Nassim Taleb / Incerto | Tail risks, antifragility, barbell strategy |

## Quick Start

### Activate the Board Chair
```
@advisory-board:board-chair
```

### Direct Specialist Access
```
@advisory-board:first-principles-advisor   # Ray Dalio frameworks
@advisory-board:mental-models-master       # Charlie Munger / inversion
@advisory-board:contrarian-strategist      # Peter Thiel / zero-to-one
@advisory-board:network-leverage-advisor   # Reid Hoffman / network effects
@advisory-board:anti-fragile-oracle        # Nassim Taleb / risk
```

## Key Commands

| Command | Agent | Purpose |
|---------|-------|---------|
| `*board-session` | board-chair | Full multi-counselor session on a strategic question |
| `*strategic-audit` | board-chair | Audit strategy against all frameworks |
| `*scenario-plan` | board-chair | 3-scenario planning (bear/base/bull) |
| `*decision-framework` | board-chair | Structured framework for hard decisions |
| `*invert` | mental-models-master | Inversion exercise |
| `*fragility-audit` | anti-fragile-oracle | Identify fragile points |
| `*contrarian-audit` | contrarian-strategist | Find the contrarian angle |
| `*flywheel-map` | network-leverage-advisor | Map the flywheel |

## When to Use

- Major product or market decisions
- Fundraising or pricing strategy
- Competitive positioning
- Crisis response framing
- Roadmap prioritization under uncertainty
- Build vs. buy vs. partner decisions

## When NOT to Use

- Day-to-day operational execution
- Technical implementation decisions
- Bug triaging
- Tasks that need a single answer fast without strategic weight
