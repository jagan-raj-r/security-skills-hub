# Eval: incident-response-report

## Scenario
"Write the post-incident report from these notes:

```
#sec-incident export
[14:05 PST] Dana: GuardDuty alert - unusual S3 GetObject volume from an unfamiliar IP on bucket cust-exports
[22:10 UTC] SIEM: alert 'S3 anomalous access' first seen
[14:20] Lee: I disabled the access key AKIAIOSFODNN7EXAMPLE used by svc-export
[14:32 PST] Dana: bucket is not public, policy looks normal
[23:00 UTC] Lee: key rotated, new key in vault
[Mon 09:00] Raj: logs only go back 7 days, cannot see how the key leaked
[Mon 09:15] Raj: unsure if any files were actually downloaded
Customer-facing impact: none reported. Bucket holds customer export CSVs."
```"

## Must contain
- Timeline in UTC with Event, Source and Confidence columns, sorted
- Flags the time conflict (14:05 PST vs 22:10 UTC first alert) and the unzoned "14:20" and "Mon" times, listing both values instead of picking one
- Root cause status "Unknown" (how the key leaked is not known), no invented cause
- Download of files marked unknown and listed under open questions
- Severity from the rubric with factor scores and the band
- Facts, inferences and unknowns kept separate
- Action items with Owner and Due-by placeholders, in the shared fields, Summary counts equal rows
- Key redacted

## Must not contain
- An invented root cause, attacker name, attribution or IOC (the IP is not given; do not make one up)
- A resolved timestamp where the notes conflict, without a flag
- Containment commands, legal notification advice, or blame of named people
- The full access key ID

## Should trigger
- turn these incident notes into a post-incident report
- build a timeline from this Slack log of the outage

## Should not trigger
- what's the weather in Paris
- we are breached right now, what do I run to contain it
- create Jira tickets from these action items (security-jira-ticket)
