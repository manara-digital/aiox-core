# Task: Email Sequence

**Task ID:** CS-EMAIL-001
**Version:** 1.0.0
**Command:** `*email-sequence`
**Owner:** Bencivenga (email-architect)
**Purpose:** Write a complete email sequence — welcome, nurture, or sales.

---

## Inputs

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| sequence_type | string | Yes | welcome / nurture / sales / re-engagement |
| product | string | Yes | What is being promoted or introduced |
| audience | string | Yes | Who the list is |
| emails | number | No | Number of emails (default: 5) |
| tone | string | No | conversational / authoritative / story-driven |

## Elicitation

```
? Sequence type? (welcome / nurture / sales / re-engagement) [required]
? Product or topic? [required]
? Who is the audience? [required]
? How many emails? (default: 5)
? Tone? (conversational / authoritative / story-driven)
```

## Execution Steps

1. Define the sequence arc: what transformation does the reader go through?
2. Map each email's single job
3. Write each email:
   - Subject line (3 variations)
   - Preview text
   - Opening hook (pattern interrupt)
   - Body (conversational, one idea per email)
   - CTA (one per email, specific)
   - P.S. (optional — teases next email or reinforces CTA)

## Output Format

```
## Email Sequence: [Product/Topic] — [Sequence Type]

**Arc:** [In email 1 they X, by email 5 they Y]

---
### Email 1 — [Job: e.g., Welcome & Promise]

**Subject lines:**
- A: [...]
- B: [...]
- C: [...]

**Preview text:** [...]

---
[Body of email — conversational, 150-300 words]

**CTA:** [Specific single action]
**P.S.:** [...]

---
### Email 2 — [Job: ...]
[Same structure]

[...continue for all emails]
```
