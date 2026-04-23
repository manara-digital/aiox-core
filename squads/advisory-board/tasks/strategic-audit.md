# Task: Strategic Audit

**Task ID:** AB-CHAIR-002
**Version:** 1.0.0
**Command:** `*strategic-audit`
**Orchestrator:** Meridian (board-chair)
**Purpose:** Audit the current strategy against multiple frameworks and surface blind spots.

---

## Inputs

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| strategy | string | Yes | Current strategy or plan to audit |
| horizon | string | No | 90 days / 1 year / 3 years |
| known_risks | string | No | Risks already identified by the team |

## Execution Steps

1. Review the submitted strategy
2. Apply each framework:
   - **Principles lens** (Axiom): Is it systematic? Are the assumptions explicit?
   - **Inversion lens** (Lattice): What would make this fail for sure?
   - **Contrarian lens** (Singularity): Is this zero-to-one or one-to-N copying?
   - **Network lens** (Nexus): Where are the flywheel and moat?
   - **Risk lens** (Talus): What are the fat tail scenarios?
3. Score overall strategic robustness: Strong / Adequate / Fragile
4. List top 5 blind spots found
5. Propose 3 adjustments

## Output Format

```
## Strategic Audit

**Strategy submitted:** [one-line summary]
**Horizon:** [90d | 1yr | 3yr]

### Framework Scores
| Framework | Score | Key Finding |
|-----------|-------|-------------|
| Principles (Axiom) | ✅/⚠️/❌ | ... |
| Mental Models (Lattice) | ✅/⚠️/❌ | ... |
| Contrarian (Singularity) | ✅/⚠️/❌ | ... |
| Network (Nexus) | ✅/⚠️/❌ | ... |
| Risk (Talus) | ✅/⚠️/❌ | ... |

### Top 5 Blind Spots
1. ...

### Recommended Adjustments
1. ...
2. ...
3. ...

**Overall Robustness:** Strong / Adequate / Fragile
```
