# Task: Hook Pack

**Task ID:** CS-HOOK-001
**Version:** 1.0.0
**Command:** `*hook-pack`
**Owner:** Ogilvy (hook-specialist)
**Purpose:** Generate 10 attention hooks for a product, ad, or content piece.

---

## Inputs

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| topic | string | Yes | Product, content piece, or offer being hooked |
| medium | string | No | social / video / email / ad / landing-page |
| audience | string | No | Who this is for |

## Output Format

```
## Hook Pack: [Topic]

**Medium:** [social / video / email / ad]

### 🔥 Controversy/Bold Claim
1. [...]

### ❓ Curiosity/Question
2. [...]
3. [...]

### ⚡ Stat/Specific Number
4. [...]

### 😱 Pain/Fear
5. [...]

### 🔄 Contrarian/Counterintuitive
6. [...]

### 📖 Story Opening
7. "When I ..."

### 💡 Insight/Revelation
8. [...]

### 🎯 Direct Address
9. "If you're [specific person who...]..."

### ⚠️ Warning
10. [...]

---
**Top 3 picks:** #[N], #[N], #[N]
**Why:** [brief reasoning on why these will stop the scroll]
```
