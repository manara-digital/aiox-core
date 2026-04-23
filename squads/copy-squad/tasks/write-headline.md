# Task: Write Headlines

**Task ID:** CS-CHIEF-001
**Version:** 1.0.0
**Command:** `*write-headline`
**Owner:** Halbert (direct-response-master) or Ogilvy (hook-specialist)
**Purpose:** Generate 10+ headline variations for a product, offer, or content piece.

---

## Inputs

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| product | string | Yes | Product or content being promoted |
| audience | string | Yes | Who this is for |
| biggest_benefit | string | No | The #1 result the audience wants |
| awareness_level | string | No | Unaware / Problem-aware / Solution-aware / Product-aware |

## Elicitation

```
? What is the product or offer? [required]
? Who is the audience? [required]
? What is the single biggest benefit or result? (optional)
? How aware is the audience? (Unaware / Problem / Solution / Product)
```

## Execution

1. Identify the biggest benefit and hook angle
2. Generate headlines across these types:
   - **Benefit headline**: leads with the direct result
   - **Curiosity/question**: opens a gap
   - **How-to**: promises a method
   - **Specific number**: uses data or specifics
   - **Warning/negative**: leads with pain or fear
   - **News/new**: frames as breakthrough
   - **Testimonial-style**: "How [person] [result]"
   - **Command**: direct instruction
   - **Story lead**: "When I ..."
   - **Contrarian**: challenges a belief

## Output Format

```
## Headline Pack: [Product]

### 🎯 Benefit Headlines
1. [...]
2. [...]

### ❓ Curiosity/Question
3. [...]
4. [...]

### 📋 How-To
5. [...]

### 🔢 Specific/Number
6. [...]

### ⚠️ Warning/Pain
7. [...]

### ⚡ News/Breakthrough
8. [...]

### 👤 Story/Testimonial-Style
9. [...]

### 🔄 Contrarian
10. [...]

---
**Top pick:** #[N] — [brief reason why]
```
