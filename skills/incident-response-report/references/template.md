# Report template

Contents: Template, Filled mini example.

## Template
```
# Incident Report: <name>
Scope: <systems, period, sources>
Assumptions: <list; context.md items used; time zone assumptions>
Summary: Critical n | High n | Medium n | Low n | Info n
Coverage: Preparation <covered|partial|no data> | Detection and analysis <...> | Containment, eradication and recovery <...> | Post-incident <...>

## Summary
<3-5 sentences: what happened, impact, status, severity with score. Facts only; mark inferences.>

## Timeline (UTC)
| UTC time | Event | Source | Confidence |
|---|---|---|---|

## Time conflicts
<Each conflict: event, values, sources, why unresolved. Or "none found".>

## Impact
Facts: <...>  Inferences: <...>  Unknown: <...>
Severity: <band> (C n, I n, A n, Sensitivity n, Scope n, Business n = total/18; overrides applied)

## Root cause
Status: Confirmed | Suspected | Unknown
Basis: <evidence and source, or "none supplied">

## What worked
- <fact with source>

## What failed
- <fact with source; process or system, never a person>

## Open questions
- <unknown item and who or what could answer it>

## Action items
| ID | Title | Severity | Location | Evidence | Impact | Fix | Ref | Owner | Due-by |
|---|---|---|---|---|---|---|---|---|---|
Owner = "TBD (role)"; Due-by = "TBD"; Ref only if verified.
```

## Filled mini example
Input notes: "10:42 PagerDuty fired on checkout 5xx. Priya: restarted pods ~11:00 IST. 05:15Z Sam: error rate normal. Root cause? maybe the 09:30 deploy, not checked. Slack says outage started 10:30 but graph shows 10:42."

```
# Incident Report: Checkout 5xx outage
Scope: checkout service, one evening; sources: alert, chat notes
Assumptions: "10:42" alert time zone not stated, treated as unknown; "IST" taken as UTC+5:30 per the note
Summary: Critical 0 | High 0 | Medium 1 | Low 1 | Info 0
Coverage: Preparation no data | Detection and analysis partial | Containment, eradication and recovery partial | Post-incident no data

## Summary
Checkout returned 5xx errors and recovered after a pod restart. Cause not established. Severity Medium (score 6/18).

## Timeline (UTC)
| UTC time | Event | Source | Confidence |
|---|---|---|---|
| unknown (10:42 local, zone unstated) | Alert fired on checkout 5xx | alert note | Low |
| ~05:30 (11:00 IST) | Pods restarted by on-call | responder note | Medium |
| 05:15 | Error rate reported normal | responder note | Medium |

## Time conflicts
- Outage start: chat says 10:30, graph says 10:42; zone unstated. Unresolved.
- Restart (~05:30 UTC) is later than "normal" report (05:15 UTC); order of events unclear.

## Root cause
Status: Unknown. Suspected, not checked: the 09:30 deploy (time zone unstated).

## Open questions
- Zone of the alert and chat times? Was the restart before or after recovery?

## Action items
| ID | Title | Severity | Location | Evidence | Impact | Fix | Ref | Owner | Due-by |
|---|---|---|---|---|---|---|---|---|---|
| IR-1 | Establish root cause | Medium | checkout deploy | responder note | repeat outage possible | Compare deploy and error logs | - | TBD (SRE lead) | TBD |
| IR-2 | Record time zones in alerts and notes | Low | on-call process | conflicting times | slow timeline rebuild | Use UTC in notes | - | TBD (on-call owner) | TBD |
```
