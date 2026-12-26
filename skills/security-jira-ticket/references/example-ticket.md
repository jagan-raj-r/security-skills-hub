# Example

Input: `HIGH /services/billing/pom.xml org.example:json-lib 2.4.1 -> 2.4.3 CVE-2099-12345 CVSS 7.5 (Trivy, prod image billing-api:1.8.0)`

```
Title: Security tickets
Scope: Trivy scan of billing-api:1.8.0
Assumptions: Component name not given

### F-1 Ticket
Summary: [SECURITY] High - Vulnerable json-lib (billing-api)
Issue type: Bug
Priority: High
Labels: security, high, CVE-2099-12345
Components: TBD
Due date: 30 days from creation

Description
- Location: org.example:json-lib@2.4.1 in /services/billing/pom.xml
- Evidence: org.example:json-lib 2.4.1 -> 2.4.3 CVE-2099-12345 HIGH
- Impact: Remote caller may degrade availability of billing-api in prod (CVSS 7.5).
- Fix: Upgrade json-lib to 2.4.3 and rebuild the image.
- Ref: CVE-2099-12345, CVSS 7.5 (version not stated)

Acceptance criteria
- [ ] json-lib is 2.4.3 or later
- [ ] Trivy rescan shows no CVE-2099-12345

Needs input: Jira component, CWE
```
