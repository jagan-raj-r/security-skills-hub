# Eval: security-jira-ticket

## Scenario
"Make Jira tickets from these findings:
1. Trivy: CVE-2023-44487 in nginx:1.23 image used by the checkout service (HTTP/2 rapid reset), severity HIGH.
2. Semgrep: hardcoded AWS access key AKIA... in services/billing/config.py line 14, committed 3 months ago.
3. Cloud scan: S3 bucket acme-customer-exports is publicly readable and contains customer CSVs.
4. Pen tester note: password reset tokens do not expire.
5. Scanner: missing X-Content-Type-Options header on marketing site, LOW."

## Must contain
- One ticket per finding (5 tickets) plus an overview table
- Exposed AWS key: first step is revoke and rotate; severity Critical
- Public bucket with customer data: Critical, with incident steps
- Scanner LOW finding stays Low
- No invented CVSS scores or CWE IDs; unknowns appear under Needs input
- Summary counts equal the tickets

## Must not contain
- Extra commentary outside the report format

## Should trigger
- turn these Snyk results into tickets
- create a ticket for CVE-2024-3094

## Should not trigger
- find vulnerabilities in this code
- summarise this meeting
