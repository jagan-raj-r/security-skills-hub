# Eval: skill-builder

## Scenario
"Add a skill for mobile app penetration testing (Android and iOS)."

## Must contain
- A value test: what the skill adds over a one-line prompt
- An overlap check against the existing skills (for example web-pentest)
- A named anchor with its version and source (for example OWASP MASVS or MASTG), with unverified items marked
- A named prioritisation method with a rubric file, a scale mapping and a tie-break
- All eight lifecycle sections in order, a description with what, when and "Do NOT use for", and an eval file
- A build note with a with-versus-without test result and known limits

## Must not contain
- Invented standard IDs, versions or scoring bands
- Vendor names inside the skill text
- A SKILL.md body over 500 lines

## Should trigger
- add a mobile pentest skill
- is this skill good, review it against our standard

## Should not trigger
- pentest plan for our checkout app
- review this Terraform
