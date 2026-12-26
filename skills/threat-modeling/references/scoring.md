# DREAD rubric

Score each 0-10, sum to 0-50. DREAD is subjective; use for relative ranking only.

| Dimension | 0-3 | 4-6 | 7-10 |
|---|---|---|---|
| Damage | minor | one account or function | mass breach or takeover |
| Reproducibility | rare race | needs conditions | every time |
| Exploitability | rare skill or physical | skilled, common tools | browser or script, no auth |
| Affected users | a handful | 10-50% or one tenant | most or all |
| Discoverability | hidden | found by scanning | obvious or public |

Exploitability by access: unauthenticated internet 8-10, authenticated 5-7, privileged or internal 2-4. Score Discoverability 7+ unless internal-only.

| Total | Severity | Priority |
|---|---|---|
| 40-50 | Critical | P0 |
| 30-39 | High | P1 |
| 20-29 | Medium | P2 |
| 0-19 | Low | P3 |

Rules:
- Damage cap: if Damage <= 5, priority is at most P1; note the cap.
- Tie-break: higher Damage, then higher Affected users.
- When torn between two values, take the higher and say why.
- Number threats by raw score; sort the table by priority, then score.
