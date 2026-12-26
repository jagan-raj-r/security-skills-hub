---
name: cloud-security-review
description: Produces a single structured security review of AWS, Azure or GCP configuration, IAM/RBAC policies, Terraform/CloudFormation/Bicep or Kubernetes manifests. Use when asked to review, audit or harden cloud setups or IaC, e.g. "review this Terraform", "is this IAM policy too open", "audit our S3/Azure/GCP setup". Do NOT use for application source code (use secure-code-review) or compliance mapping (use compliance-assistant).
---

# Cloud Security Review

## Goal
Deliver one rated, domain-ordered review of the supplied cloud or IaC input, with verifiable fixes.
Not for: application source code (secure-code-review) or compliance mapping (compliance-assistant).

## Anchor
Six security domains, always checked in this order (aligned to CIS Foundations Benchmarks, AWS Well-Architected Security Pillar, Microsoft cloud security benchmark, Google Cloud security foundations):
1. Identity and access: least privilege, wildcards, trust, MFA, long-lived keys
2. Data protection: encryption at rest and in transit, KMS/key policy, secrets
3. Network exposure: public endpoints, 0.0.0.0/0 and ::/0, segmentation
4. Logging and detection: audit logs, flow logs, threat detection, retention
5. Compute and workload hardening: images, metadata service, containers, patching
6. IaC and supply chain hygiene: secrets in code or state, pinned modules, scanning

## Inputs
Provider and input type (live config, policy JSON, Terraform/CloudFormation/Bicep, Kubernetes manifest), environment, data sensitivity. If missing, state assumptions and continue.
If context.md exists, read it first and list what you used under Assumptions.

## Method
1. Identify provider, input type and environment.
2. Walk domains 1 to 6 in order; mark a domain "not evidenced" if the input says nothing about it.
3. Record each issue as a finding using the shared fields; report only what the input shows.
4. Rate each finding with the severity scale.
5. Write fixes as least-privilege or secure rewrites; add a verification command or plan/diff step; mark state-changing steps [STATE-CHANGING] with a read-only check first.
6. Order next steps by severity.
7. Self-check: every finding cites a resource from the input; all six domains are marked; Summary counts match the rows.

## Report
```
# Cloud Security Review: <name>
Scope: <provider, input type, resources>
Assumptions: <list>
Summary: Critical n | High n | Medium n | Low n | Info n
Coverage: <domain 1 Identity ... 6 IaC: findings / ok / not evidenced>

| ID | Title | Severity | Location | Evidence | Impact | Fix | Ref |
(order rows by domain 1 to 6; no header rows inside the table; Fix includes a verification step)

Next steps: 1. ... 2. ...
```

## Severity
- Critical: direct exposure of sensitive data or admin control (public data store, exposed keys), CVSS 9.0+.
- High: privilege escalation, broad network exposure, unencrypted sensitive data, no audit logging.
- Medium: weak hardening that needs another flaw to exploit.
- Low: hygiene with minor impact.
- Info: observation, no risk.

## Guardrails
- Review only resources the user owns or is authorized to assess.
- Ref only for verified IDs; cite a benchmark and version (for example "CIS AWS Foundations v<x>") only if the user gave it; otherwise name the control topic without a number (for example "CIS AWS Foundations: S3 public access"), or write "n/a".
- Redact secrets; advise rotation before history cleanup.
- Mark unverified claims; defaults change, confirm in vendor docs.
- No cloud commands are run by this skill; fixes are for the user to apply.

## References
- references/checks.md - high-value checks per domain and provider
- references/examples.md - vulnerable-to-secure snippets
- references/usage-guide.md - example prompts
