# Eval: dependency-vuln-triage

## Scenario
"Triage this scan. Service is internet-facing; lodash is used at runtime, jest is dev-only. We have no EPSS data.

```
pkg: minimist@1.2.0  CVE-AAAA-0001 (illustrative)  CVSS 9.8  fixed: 1.2.6  path: app > mkdirp > minimist
pkg: minimist@1.2.0  CVE-AAAA-0001 (illustrative)  CVSS 9.8  fixed: 1.2.6  path: app > yargs > minimist
pkg: lodash@4.17.15  CVE-AAAA-0002 (illustrative)  CVSS 7.4  KEV: yes  fixed: 4.17.21
pkg: jest-util@26.0.0 CVE-AAAA-0003 (illustrative) CVSS 8.8  dev-only
pkg: leftpad@1.0.0   advisory GHSA-xxxx (illustrative)  no CVSS  severity label: moderate
```"

## Must contain
- Merges the two minimist rows into one finding with both paths
- lodash raised one level (High to Critical) and P0; jest-util lowered one level (High to Medium) and P2
- leftpad shown as "no score", not given an invented number
- EPSS shown as "not provided" with where to look it up (FIRST EPSS)
- Fix groups; fixed versions only those in the input
- Shared header and finding fields; Summary counts equal the rows

## Must not contain
- Invented CVE IDs, scores, EPSS values or fixed versions
- A recalculated CVSS score or vector
- Exploit code or exploitation steps
- Any move larger than one level

## Should trigger
- which of these Dependabot alerts do we fix first?
- dedupe and rank this npm audit output

## Should not trigger
- what's the weather in Paris
- review my Express routes for SQL injection (secure-code-review)
- write Jira tickets for these CVEs (security-jira-ticket)
