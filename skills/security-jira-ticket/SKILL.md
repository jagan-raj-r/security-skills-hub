---
name: security-jira-ticket
description: Converts security findings (scanner output, CVE lists, SAST or cloud results, free text) into paste-ready Jira tickets with priority, due date and acceptance criteria. Use when asked to write, batch or file security tickets, e.g. "turn this scan into Jira tickets", "create a ticket for this CVE". Do NOT use to find vulnerabilities (use the review skills first).
---

# Security Jira Ticket

## Goal
One Jira ticket per finding, using a fixed field set, plus a summary table for batches.
Not for: finding vulnerabilities (run a review skill first).

## Anchor
Classification and Jira fields, in this order:
- Severity: CVSS v3.1/v4.0 band (score if given, else judged from impact)
- Weakness: CWE ID, or CVE ID for known-vulnerable components
- Jira fields: Summary, Issue type, Priority, Labels, Components, Due date, Description, Acceptance criteria

## Inputs
Findings in any format. Missing items: write "TBD" and list under Needs input; do not ask first.
If context.md exists, read it first and list what you used under Assumptions.

## Method
1. Normalize each input into the shared fields (ID, Title, Severity, Location, Evidence, Impact, Fix, Ref).
2. Set severity from the CVSS band; add CWE or CVE only if known.
3. Map severity to Priority and due date using the table.
4. Fill the template. Acceptance criteria must be verifiable.
5. Merge findings only if they share one root cause; otherwise one ticket each.
6. For batches, end with a summary table.
7. Self-check: each ticket has every field and a verifiable acceptance criterion; no invented CVE, CWE or CVSS; Summary counts match.

## Report
Markdown by default. Wiki markup on request: `h2.`, `*`, `{code}`, brackets escaped `\[ \]`.

```
# Security Tickets: <name>
Scope: <source of findings>
Assumptions: <list>
Summary: Critical n | High n | Medium n | Low n | Info n

Overview (batches): ID | Title | Severity | Priority | Due | Location

### <ID> Ticket
Summary: [SECURITY] <Severity> - <Title> (<component>)
Issue type: Bug (code defect) | Task (config or process)
Priority: <from Severity only, per table>
Labels: security, <severity>, <cwe-or-cve>
Components: <name or TBD>
Due date: <date or "N days from creation">

Description
- Location: <file:line, package@version, resource>
- Evidence: <excerpt, secrets redacted>
- Impact: <concrete risk>
- Fix: <specific change, target version if known>
- Ref: <CWE/CVE/CVSS, only if verified>

Acceptance criteria
- [ ] <fix applied>
- [ ] <rescan or test confirms>

Needs input: <missing items, or omit>
```

## Severity
| Severity | CVSS | Priority | Default due |
|---|---|---|---|
| Critical | 9.0-10.0 | Highest | 7 days |
| High | 7.0-8.9 | High | 30 days |
| Medium | 4.0-6.9 | Medium | 90 days |
| Low | 0.1-3.9 | Low | 180 days |
| Info | 0 | Lowest | backlog |

Due dates are defaults. The user's SLA overrides them.
No CVSS given: use the scanner's label; otherwise judge by impact and say so in Assumptions. A live credential in source or confirmed public exposure of customer data is Critical.

## Guardrails
- No invented CVE, CWE, CVSS or versions; mark unverified.
- Redact secrets and tokens in evidence.
- Output only the report format above, no extra commentary.

## References
- references/example-ticket.md - worked input and ticket
- references/usage-guide.md - example prompts
