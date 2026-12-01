# Retry mechanisms

> Month 2 · Integration core · Priority: High
> **Last reviewed:** (date) · **Confidence (1-5):** (rate after explaining aloud without notes)

## 1. In one line
What it is and why it exists.

## 2. My explanation
Write this from memory, in your own words, as if teaching a colleague. Do not copy from docs.

## 3. What to cover
- [ ] Exponential backoff with jitter
- [ ] Retry only on retryable errors (5xx, timeouts, 429; not 400/401)
- [ ] Max attempts
- [ ] Retry via Queueable or Scheduled Apex
- [ ] Retry-count field on a log record

## 4. Key facts
| Item | Value / Rule | Notes |
|---|---|---|
|  |  |  |

## 5. Code
Bad version:

```apex
// what goes wrong
```

Fixed version:

```apex
// minimal working example
```

## 6. Gotchas
- Mistakes I made, or things interviewers love to ask

## 7. Interview Q&A
**Q1:**
**A1 (2-minute answer):**

**Q2:**
**A2:**

**Q3:**
**A3:**

## 8. References and my repos
- Docs / Trailhead:
- Related project repo: (paste GitHub link)
