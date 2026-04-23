# Task: Full Board Session

**Task ID:** AB-CHAIR-001
**Version:** 1.0.0
**Command:** `*board-session`
**Orchestrator:** Meridian (board-chair)
**Purpose:** Convene all counselors on a strategic question and deliver synthesized counsel.

---

## Inputs

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| question | string | Yes | The strategic question or decision to be counseled on |
| context | string | No | Relevant background, constraints, available data |
| urgency | string | No | Immediate / This week / This quarter |

## Elicitation (if missing)

```
? What is the strategic question or decision? [required]
? What context should the board have? (background, constraints, current options)
? What is the urgency? (Immediate | This week | This quarter)
? Are there specific counselors you want to prioritize? (optional)
```

## Execution Steps

1. **Frame** — Restate the question in 1-2 sentences. Confirm with user.
2. **Route** — Identify which counselors are most relevant. State why.
3. **Counsel** — Engage each relevant counselor in sequence or parallel per `wf-board-session.yaml`
4. **Synthesize** — Produce unified recommendation with dissenting views noted
5. **Action** — Propose 1-3 concrete next actions

## Output Format

```
## Board Session: [Question]

**Stakes:** [Low | Medium | High | Existential]
**Counselors Engaged:** [list]

### ⚙️ Principles View (Axiom)
[2-3 bullets]

### 🧩 Mental Models View (Lattice)
[2-3 bullets]

### 🎯 Contrarian View (Singularity)
[2-3 bullets]

### 🔗 Network View (Nexus)
[2-3 bullets — if relevant]

### 🦢 Risk View (Talus)
[2-3 bullets]

---
## Synthesis

**Recommendation:** [clear, actionable statement]
**Confidence:** [Low | Medium | High]
**Key dissent:** [strongest counterargument]

## Next Actions
1. ...
2. ...
3. ...
```
