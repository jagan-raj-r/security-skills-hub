# Prioritisation menu

Pick one method per skill. Write its rubric in the new skill's references/scoring.md, with an anchor example for each factor, a tie-break, and a mapping to Critical, High, Medium, Low, Info. Do not let the model rate by feel.

Contents: Methods, Rules, Status of facts.

## Methods
| Use | Method | Notes |
|---|---|---|
| Design-level threats, no CVE | STRIDE to find, DREAD to rank (five factors, 0-10 each, total /50) | Subjective, so anchor each factor. See skills/threat-modeling/references/scoring.md. |
| Vulnerabilities in apps, APIs, code | OWASP Risk Rating: likelihood and impact, each the average of factor scores | Works on unconfirmed findings and plans. |
| A known CVE or scanner result | CVSS (FIRST). Bands: 0.1-3.9 Low, 4.0-6.9 Medium, 7.0-8.9 High, 9.0-10.0 Critical | Use the vector the scanner or advisory gives. Do not compute one without the metrics. |
| Cloud configuration | Likelihood x impact, raised by internet exposure, data sensitivity and chaining | Define each raise as a fixed step, for example +1 level. |
| Compliance gaps | 5x5 likelihood x impact matrix, plus an audit-blocking flag | |
| Tickets | Inherit the finding's score; add priority and due date | Do not re-score. |

## Rules
- One method per skill. Mixing methods in one report breaks comparison.
- Show the score and its factors in the report, not just the label.
- State the tie-break, for example highest impact first.
- A cap or override must be written in the rubric, for example "cap at High if impact is below 5".
- If the input cannot support a factor, mark it "unverified" and do not guess.

## Status of facts
- Verified at owasp.org (search result): the OWASP Risk Rating method is Risk = Likelihood x Impact. Likelihood comes from threat agent and vulnerability factors. Impact comes from technical and business factors. Each is an average.
- Unverified: the exact factor list and the 0-9 Low, Medium, High band edges. Read https://owasp.org/www-community/OWASP_Risk_Rating_Methodology before writing the rubric.
- CVSS bands above are the published FIRST qualitative scale. Confirm the version (v3.1 or v4.0) the user wants.
- DREAD is not an official standard. State that it ranks threats within one model only.
