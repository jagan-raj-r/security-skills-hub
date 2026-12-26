# Incident severity rubric

No existing row in the hub's prioritisation menu covers incidents, so this is a hub-defined rubric. It is not an official standard. It ranks incidents only against each other within this skill.

## Factors (score each 0-3)
| Factor | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Confidentiality | none | internal data exposed | confidential data exposed | regulated, credential or customer data exfiltrated or exposed publicly |
| Integrity | none | minor unauthorised change, reverted | production data or config altered | trusted systems, code or backups tampered |
| Availability | none | brief degradation | partial outage of a service | full outage of a critical service, or prolonged |
| Data sensitivity | none | public or low | internal or business | regulated, secrets, customer or health data |
| Scope | one non-critical asset or user | a few assets or users | one business unit or many users | organisation-wide, or many customers |
| Business impact | none | minor cost or effort | customer-visible or revenue effect | major revenue, safety or legal effect |

Score only what the notes support. If a factor is not evidenced, write "unverified" and score it 0 (state this in Assumptions).

## Score and bands
Total /18, then apply the overrides.
| Total | Severity |
|---|---|
| 0 | Info |
| 1-4 | Low |
| 5-8 | Medium |
| 9-13 | High |
| 14-18 | Critical |

Overrides (written, not discretionary):
- Confirmed exfiltration of regulated or customer data: at least High.
- Confirmed loss of control of a production identity provider or signing key: Critical.
- Near miss with no impact: cap at Low.

Tie-break: when two bands fit, choose the higher; when a total is on an edge, the highest single factor decides.

## Anchor examples
- Confidentiality 3: customer database export found on a public bucket.
- Integrity 2: production config changed by an unknown account.
- Availability 3: checkout down for hours.
- Scope 1: one developer laptop.
- Business impact 2: customers saw errors and opened tickets.

## Action item priority
Action items inherit the incident band. Suggested due-by placeholders (the user's SLA overrides): Critical 7 days, High 30, Medium 90, Low 180, Info backlog. Containment actions still open (credential rotation, log preservation, access review) are due Immediately or within 24 hours whatever the band. Show "Due-by: TBD" when no SLA is given.

## NIST SP 800-61 mapping
Verified at csrc.nist.gov: Rev. 3 was published April 2025 as "Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile" and supersedes Rev. 2.
Report headings use the Rev. 2 phase names. Mapping to CSF 2.0 functions:
- Preparation: Govern, Identify, Protect
- Detection and analysis: Detect, with analysis under Respond
- Containment, eradication and recovery: Respond, Recover
- Post-incident activity: improvement (Identify)
Unverified: the exact Rev. 3 category IDs and how Rev. 3 draws its own lifecycle figure (the official page did not state phase names, and the PDF could not be read). Do not cite category IDs in a report until checked.
