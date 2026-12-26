# Usage guide

Example prompts:

- "Triage this npm audit JSON and tell me what to fix first." (paste output)
- "Here are 200 Dependabot alerts. De-duplicate and rank them."
- "Which Trivy findings can wait? Our service is internal only."
- "Group these pip-audit results by the upgrade that fixes the most."
- "Triage this scan using the KEV list I pasted."

Tips:
- Paste raw scanner output; the more of CVSS, EPSS, KEV and fixed versions it has, the fewer "not provided" fields.
- For more accurate results, add a context.md (internet-facing or internal, runtime vs dev, SLAs, known unused packages) next to the input. Without it the skill treats unknown exposure and reachability as worst case and says so.
- Scanner output changes between runs. Re-check KEV and EPSS before acting, since they update.
- To turn the result into tickets, hand it to security-jira-ticket.
