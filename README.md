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
| [web-pentest](./skills/web-pentest) | Web app and API pentest planning, test cases and reports |
| [secure-code-review](./skills/secure-code-review) | Security code review with severity-rated findings and secure rewrites |
| [security-jira-ticket](./skills/security-jira-ticket) | Turns findings into structured JIRA tickets |
| [threat-modeling](./skills/threat-modeling) | STRIDE + DREAD threat models with diagrams and mitigations |
| [compliance-assistant](./skills/compliance-assistant) | Control mapping and gap analysis for SOC 2, ISO 27001, PCI-DSS, HIPAA, GDPR |
| [cloud-security-review](./skills/cloud-security-review) | AWS/Azure/GCP misconfigurations, IAM review, IaC security |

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

---

## Known Limits

- Each skill was tested end to end on one realistic scenario, and `secure-code-review` also on OWASP Juice Shop. A plain prompt finds the same vulnerabilities; what the skills add is a fixed report, scored and ordered findings, concrete fixes and a recheck step.
- Only Claude models were used in testing. The skills follow the shared `SKILL.md` format, but ChatGPT and Gemini behaviour is untested.
- Some reference IDs (WSTG test IDs, CIS benchmark versions, OWASP LLM Top 10 names, SOC 2 sub-criterion titles) are marked "unverified" inside the files. Check them against the source before relying on them.
- Severity ratings are the model's judgement guided by a rubric. Review them before acting on them.
- These skills support authorized security work only.

---

## License

MIT License - Free to use and modify
