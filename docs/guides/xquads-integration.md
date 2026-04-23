# Xquads Integration Guide

> How to use Xquads-inspired squads in AIOX.

**Added:** 2026-04-23 | **Reference:** <https://sowsales.com.br/xquads/squads>

---

## What Are Xquads?

Xquads is a catalog of ready-made AI squad packs — each squad is a team of specialized
agents built around documented real-world frameworks (experts, methodologies, playbooks).
Instead of generic agents, Xquads squads simulate the thinking patterns of named frameworks.

This integration adapts the Xquads concept natively into AIOX's squad architecture.

---

## Available Squads

### Advisory Board (`squads/advisory-board/`)

Strategic counsel from 5 frameworks: Ray Dalio, Charlie Munger, Peter Thiel, Reid Hoffman, Nassim Taleb.

**Best for:** Major decisions, strategy reviews, roadmap prioritization, crisis framing.

```
@advisory-board:board-chair
```

Key commands: `*board-session`, `*strategic-audit`, `*scenario-plan`, `*decision-framework`

---

### Copy Squad (`squads/copy-squad/`)

Elite copywriting from 5 practitioners: Gary Halbert, Eugene Schwartz, Gary Bencivenga, David Ogilvy, Russell Brunson.

**Best for:** Landing pages, email campaigns, offer design, ad hooks, VSL scripts.

```
@copy-squad:copy-chief
```

Key commands: `*write-headline`, `*craft-offer`, `*email-sequence`, `*hook-pack`, `*campaign-launch`

---

### Data Squad (`squads/data-squad/`)

Data-driven strategy from 5 practitioners: Sean Ellis, Avinash Kaushik, Lincoln Murphy, Ron Kohavi, Peter Fader.

**Best for:** Growth audits, retention diagnosis, A/B test design, CLV modeling, metric strategy.

```
@data-squad:data-chief
```

Key commands: `*growth-audit`, `*metric-analysis`, `*retention-analysis`, `*experiment-design`, `*growth-sprint`

---

## Squad Structure

Each Xquads squad follows the standard AIOX squad layout:

```
squads/{squad-name}/
├── config.yaml          # Squad definition — agents, tiers, handoffs
├── README.md            # Quick start and command reference
├── agents/              # Agent .md files (one per specialist)
├── workflows/           # Multi-phase workflows (.yaml)
└── tasks/               # Task definitions (.md)
```

## Activation Patterns

### Via squad prefix (recommended)

```
@{squad}:{agent-id}
```

Examples:

```
@advisory-board:board-chair
@copy-squad:copy-chief
@data-squad:data-chief
```

### Via AIOX routing

```
/AIOX:squads:{agent-id}
```

### Direct specialist access (skip the orchestrator)

```
@advisory-board:contrarian-strategist
@copy-squad:offer-engineer
@data-squad:experiment-designer
```

---

## Adding More Xquads Squads

To add a new squad from the Xquads catalog:

1. Create `squads/{squad-name}/` with the standard structure
2. Define `config.yaml` following the pattern in existing squads
3. Create agent `.md` files — each agent must have:
   - `ACTIVATION-NOTICE` header
   - Complete YAML block with `agent`, `persona_profile`, `commands`
4. Add entry to `AGENTS.md` under the Xquads Squads section
5. Add entry to this guide

Reference catalog: <https://sowsales.com.br/xquads/squads>

Available but not yet integrated: Brand Squad, C-Level Squad, Cybersecurity Squad,
Design Squad, Hormozi Squad, Movement Squad, Storytelling Squad, Traffic Masters.
