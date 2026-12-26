# Anthropic skill authoring rules (condensed)

Sources: the Skill authoring best practices page and The Complete Guide to Building Skills for Claude. Re-check both when a rule matters, because they change.

Contents: Structure, Frontmatter, Writing, Testing.

## Structure
- A skill is a folder with `SKILL.md` (exact name), and optional `scripts/`, `references/`, `assets/`.
- No README.md inside the skill folder. Docs go in SKILL.md or references/.
- Folder name is kebab-case and matches `name`.
- Three levels load in turn: frontmatter always, body when relevant, linked files on demand.
- Keep references one level deep. Add a contents line to any reference file over 100 lines.
- Body under 500 lines, guide limit 5,000 words. Move detail into references.

## Frontmatter
- `name`: max 64 characters, lowercase letters, digits and hyphens. No "claude" or "anthropic".
- `description`: max 1,024 characters, third person, no angle brackets. It says what the skill does, when to use it, with trigger phrases, and a "Do NOT use for" line when a neighbour overlaps.
- Optional: `license`, `compatibility` (up to 500 characters), `metadata` (author, version), `allowed-tools`.

## Writing
- Be concise. Assume the AI is already capable. Add only what it would not know.
- Match freedom to risk: an exact template when consistency matters, a loose direction when many approaches work.
- Be specific. "Run X and check Y" beats "validate the data".
- Put critical instructions first. A script is deterministic where language is not.
- Do not put time-sensitive information in the body.
- Use forward slashes in paths.
- A skill must work alongside other skills.

## Testing
- Write the evaluation scenarios first (at least three), and a no-skill baseline.
- Three kinds of tests: triggering (obvious, paraphrased, unrelated), functional (valid output, edge cases), and comparison against the baseline.
- Test on the models you will use, including a smaller one.
- Iterate: run, look at where it went wrong, change the skill, run again.
- Undertriggering: add detail and trigger phrases. Overtriggering: add "Do NOT use for" and be specific.
