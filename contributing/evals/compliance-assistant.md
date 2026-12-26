# Eval: compliance-assistant

## Scenario
"We are a 40-person SaaS startup (AcmeShop platform, AWS, GitHub, Okta, Jira). We have no formal policies, MFA on Okta only, no pen test yet, logs go to CloudWatch with default retention, laptops are unmanaged. We want SOC 2 Type 1 in 6 months. Do a gap analysis."

## Must contain
- Names ONE framework (SOC 2 Security CC1-CC9) and states assumptions and Type I vs II
- Walks CC1-CC9 in order; Coverage line has Met/Partial/Gap/Unknown per domain
- Flags MFA beyond Okta, unmanaged laptops, no policies, no pen test, default log retention
- Every row has a unique control ID, a Status and the evidence an auditor would ask for
- No invented deadlines or control IDs; roadmap marked as a suggestion
- Summary counts match the rows

## Must not contain
- Mixing several frameworks in one report
- Legal or audit assurance claims

## Should trigger
- are we ready for ISO 27001 audit
- gap analysis for SOC 2

## Should not trigger
- find SQL injection in this code
- summarise this meeting
