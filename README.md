# Security Skills Hub

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skills](https://img.shields.io/badge/Skills-6-blue)](#available-skills)
[![GitHub stars](https://img.shields.io/github/stars/jagan-raj-r/security-skills-hub?style=social)](https://github.com/jagan-raj-r/security-skills-hub)
[![GitHub last commit](https://img.shields.io/github/last-commit/jagan-raj-r/security-skills-hub)](https://github.com/jagan-raj-r/security-skills-hub/commits)

A collection of reusable Agent Skills (`SKILL.md`) designed to automate security workflows, accelerate pentesting, and enhance code security reviews. 
**Built by security pros, for security pros.**

---

## Available Skills

| Skill | What it does |
|---|---|
| [web-pentest](./skills/web-pentest) | Web app pentest planning, test cases and reports (OWASP Top 10, WSTG) |
| [secure-code-review](./skills/secure-code-review) | Security code review with severity-rated findings and secure rewrites |
| [security-jira-ticket](./skills/security-jira-ticket) | Turns findings into structured JIRA tickets |
| [threat-modeling](./skills/threat-modeling) | STRIDE + DREAD threat models with diagrams and mitigations |
| [compliance-assistant](./skills/compliance-assistant) | Control mapping and gap analysis for SOC 2, ISO 27001, PCI-DSS, HIPAA, GDPR |
| [cloud-security-review](./skills/cloud-security-review) | AWS/Azure/GCP misconfigurations, IAM review, deployed config |
| [api-pentest](./skills/api-pentest) | REST/GraphQL API assessment against OWASP API Top 10:2023 |
| [mobile-pentest](./skills/mobile-pentest) | Android/iOS app assessment against OWASP MASVS and MASTG |
| [iac-security-review](./skills/iac-security-review) | Pre-deploy review of Terraform, Kubernetes, Docker with corrected snippets |
| [dependency-vuln-triage](./skills/dependency-vuln-triage) | Ranks scanner output using CVSS, KEV, EPSS and reachability |
| [incident-response-report](./skills/incident-response-report) | Turns incident notes into a fact-checked post-incident report |

Each skill folder contains a `SKILL.md` (the skill itself) and `references/usage-guide.md` (examples and tips).

## Repo Layout

```
skills/
  <skill-name>/
    SKILL.md            # name + description frontmatter, then the instructions
    references/         # supporting docs loaded on demand
contributing/           # optional: how to add a skill, and how to test one
```

Want to add a skill? Start from [contributing/skill-builder](./contributing/skill-builder): it holds the hub lifecycle (goal, anchor method, prioritisation framework, report template, guardrails, recheck) and Anthropic's authoring rules. To test a skill with and without it, see [contributing/evals](./contributing/evals).

## How to Use

Copy a skill folder from `skills/` into the skills directory of your tool. Check each vendor's current docs for the exact path.

- **Claude Code**: `.claude/skills/<skill-name>/` (project) or `~/.claude/skills/` (personal)
- **Codex**: `.agents/skills/<skill-name>/`
- **Gemini CLI**: `.gemini/skills/<skill-name>/` (it also reads `.agents/skills/`)

The `SKILL.md` format is the same everywhere; only the directory name differs. These paths come from third-party sources, so confirm them in each vendor's docs.

No skill tool? Paste the body of `SKILL.md` (below the frontmatter) into a custom instructions field, Gem or Claude Project.

## Tip: Add Your Own Context

Every skill works as is. For more accurate results, add a `context.md` next to your work and tell the AI to read it first. Useful content: what the system does, tech stack, environments, data sensitivity, existing controls, known accepted risks and the standards you follow.

---

## Known Limits

- AI output varies from run to run. Run it twice on important work and compare.
- Findings can be wrong, missed or rated too high or too low. Always verify them before acting.
- Reference IDs and control names can be out of date or marked "unverified". Check them against the official source.
- The AI only sees what you give it. Missing scope, code or configuration means missing findings.
- Treat the output as a draft for a human security reviewer, not a final sign-off.
- These skills support authorized security work only.

---

## License

MIT License - Free to use and modify
