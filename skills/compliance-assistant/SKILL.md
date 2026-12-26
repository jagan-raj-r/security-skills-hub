---
name: compliance-assistant
description: Produces a control-mapping and gap-analysis report for one named compliance framework (SOC 2, ISO/IEC 27001:2022, PCI DSS v4.0.1, HIPAA Security Rule, GDPR, or NIST CSF 2.0). Use when the user asks for audit readiness, control mapping, gap analysis, evidence lists, or "are we ready for SOC 2/ISO 27001". Do NOT use for technical vulnerability findings (use cloud-security-review or secure-code-review).
---

## Goal
One control-mapping and gap-analysis report against the control catalog of a single framework, with evidence needs and a prioritized remediation roadmap.
Not for: technical vulnerability findings (cloud-security-review, secure-code-review).

## Anchor
The control catalog of the ONE selected framework, walked domain by domain in catalog order (IDs and domains in references/frameworks.md):
- SOC 2: CC1-CC9, then only the selected A, C, PI, P criteria
- ISO/IEC 27001:2022: clauses 4-10, then Annex A.5 to A.8
- PCI DSS v4.0.1: Requirements 1-12
- HIPAA: 45 CFR 164.308, 164.310, 164.312, 164.314, 164.316
- GDPR: security and accountability articles
- NIST CSF 2.0: GV, ID, PR, DE, RS, RC

## Inputs
- Framework and version, scope (systems, entities, data), audit type. If the framework is missing, ask once; if still unnamed, assume SOC 2 Security (CC1-CC9) and state it.
- Current controls, policies, tools. If absent, mark affected rows Unknown.
- Assume the latest version and state it.
- If context.md exists, read it first and list what you used under Assumptions.

## Method
1. Confirm framework, version and scope; state assumptions.
2. List the framework's control domains in catalog order.
3. Map each stated user control to specific control IDs; note partial coverage.
4. Classify every domain item: Met, Partial, Gap, Unknown.
5. For each Partial, Gap and Unknown, name the evidence an auditor would request.
6. Rank gaps by risk and audit impact into a roadmap.
7. Self-check: one framework only; every row has a unique control ID and a Status; Summary counts match the rows.

## Report
```
# Compliance Gap Analysis: <framework + version>
Scope: <systems, entities>
Assumptions: <list>
Summary: Critical n | High n | Medium n | Low n | Info n
Coverage: <control domain: Met n | Partial n | Gap n | Unknown n>

| ID | Title | Severity | Location | Evidence | Impact | Fix | Ref | Status |
|----|-------|----------|----------|----------|--------|-----|-----|--------|
ID = control ID (for SOC 2 use the sub-criterion, e.g. CC6.1, and fill Ref with it); one row per criterion, add -a, -b if several findings share one; Severity = risk of the gap (Met = Info); Status = Met/Partial/Gap/Unknown; Ref only if verified.

## Roadmap
1. Audit-blocking or Critical/High gaps: action, owner role
2. Medium gaps
3. Low and Info, automation opportunities
```

## Severity
Gap risk. Critical: required control absent, likely audit failure or active exposure. High: required control weak or untested. Medium: partial control, documentation or consistency gaps. Low: minor or addressable-by-policy. Info: observation or Met.

## Guardrails
- Not legal or audit advice; confirm with the auditor, assessor or counsel. Applicability of GDPR or HIPAA is a legal call.
- Never invent control IDs, percentages or deadlines; mark unverified IDs "unverified".
- Paraphrase gated standard text; do not reproduce it.
- Cross-framework mappings are approximate; say so.
- Redact secrets and personal data.

## References
- references/frameworks.md - domain lists and verified IDs; load before citing any ID
- references/templates.md - policy skeleton and Statement of Applicability row
- references/usage-guide.md - example prompts
