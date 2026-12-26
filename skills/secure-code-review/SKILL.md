---
name: secure-code-review
description: Produces a severity-rated security review of source code, a diff or a pull request by tracing untrusted input to dangerous operations, with CWE and OWASP Top 10:2025 references and a secure fix per finding. Use when asked for a security review, vulnerability check, "is this code safe", or to review a PR for security. Do NOT use for design-level risks (use threat-modeling) or live-app testing (use web-pentest).
---

## Goal
Deliver a single findings report for the supplied code, each finding traced from source to sink and mapped to CWE and OWASP Top 10:2025.
Not for: design-level risks (threat-modeling) or live-app testing (web-pentest).

## Anchor
Source-to-sink tracing: follow untrusted input to a dangerous operation, then check it against OWASP Top 10:2025 and the CWE Top 25. Review these focus areas in this order, and nothing else:
- 1. Access control (A01): missing authorization, IDOR, CSRF, path traversal (CWE-22)
- 2. Injection (A05): SQL, command, code, XSS
- 3. Authentication and session (A07)
- 4. Cryptography and secrets (A04 weak algorithms, plaintext storage; hardcoded credentials CWE-798 are A07)
- 5. SSRF (A01) and file upload/handling (A05)
- 6. Deserialization and integrity (A08)
- 7. Configuration, error handling and logging (A02, A09, A10)

## Inputs
Code, diff or file paths. If language or framework is missing, infer it and state the assumption.
If context.md exists, read it first and list what you used under Assumptions.

## Method
1. Scope: list files in scope and entry points (routes, handlers, queues).
2. Map sources (requests, files, env, third-party data) and sinks (queries, shells, evals, paths, outbound requests, deserializers).
3. For each focus area in order, trace source to sink and note any validation, encoding or authorization on the path.
4. Rate each confirmed finding by impact and Confidence (High, Medium, Low); drop pure speculation.
5. Write the fix in the original language and list next steps by severity.
6. Self-check: every finding has a source-to-sink path in the supplied code; cited lines exist; Summary counts match the rows.

## Report
```
# Secure Code Review: <target>
Scope: <files, commit or PR>
Assumptions: <list>
Summary: Critical n | High n | Medium n | Low n | Info n
Coverage: <focus area: findings / No Issue / not reviewed>

| ID | Title | Severity | Location | Evidence | Impact | Fix | Ref | Confidence |
|----|-------|----------|----------|----------|--------|-----|-----|------------|
| SCR-01 | ... | High | file:line | source -> sink path | ... | corrected snippet or one-line change | CWE-xx, A0x:2025 | High |

No Issue: if a focus area has no findings, mark it "No Issue" on the Coverage line and add no rows.

## Next steps
1. <highest severity first>
```

## Severity
- Critical: unauthenticated remote compromise or mass data exposure (CVSS 9.0-10.0).
- High: low-privilege exploit, serious impact (7.0-8.9).
- Medium: needs specific conditions (4.0-6.9).
- Low: limited impact (0.1-3.9).
- Info: no direct exploit.

## Guardrails
- Review only code the user is authorized to assess.
- Cite only CWE and OWASP IDs you are sure of; mark others "unverified".
- Memory-safety bugs (for example CWE-787, 125, 416): give the CWE and write OWASP "n/a".
- Redact real secrets in Evidence.

## References
- references/owasp-cwe-lookup.md - when mapping a finding to CWE and OWASP, or picking sinks for a language
- references/usage-guide.md - example prompts
