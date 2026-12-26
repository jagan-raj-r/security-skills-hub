# Lifecycle template

Contents: SKILL.md skeleton, Eval skeleton.

## SKILL.md skeleton
```
---
name: your-skill-name
description: Produces <one deliverable> from <input> using <named method>. Use when asked to <trigger>, <trigger>, or "<example request>". Do NOT use for <other task> (use <other-skill>).
---

# Title

## Goal
One sentence: the single deliverable.
Not for: <neighbouring task> (<other-skill>).

## Anchor
<Named method and version>. Walk these areas in order, and nothing else:
- 1. <area> (<standard ID>)

## Inputs
What the user must give. If missing, assume <default> and state it.

## Method
1. <Action with a visible result.>
2. Score each finding with the method in references/scoring.md.
3. Write the fix for each finding as a specific change.

## Prioritisation
<Method name>. Score shown in the report. Tie-break: <rule>. Bands: <score to Critical..Info>.

## Report
<Shared header, the fixed template, finding fields>

## Guardrails
- <At most five hard limits>

## Recheck
- Summary counts equal the rows.
- Every row has all fields and a score.
- No invented IDs, versions or bands.
- <One check specific to this skill>

## References
- references/scoring.md - rubric, anchor examples, tie-break
```

## Eval skeleton
```
# Eval: your-skill-name
## Scenario
<Realistic request with the input pasted in.>
## Must contain
- <Checkable statement tied to the goal>
## Must not contain
- <Invented IDs, claims about things not in the input>
## Should trigger
- <Prompt>
## Should not trigger
- <Unrelated prompt>
- <Prompt that belongs to a neighbouring skill>
```
