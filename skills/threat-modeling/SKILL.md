---
name: threat-modeling
description: Produces a focused threat model for a system, feature or architecture using Shostack's four questions, STRIDE per element on a data flow diagram, and DREAD ranking. Use when asked to threat model, review a design for threats, or prioritize design-level risks, e.g. "what could go wrong with this architecture". Do NOT use for reviewing code line by line (use secure-code-review).
---

## Goal
One threat model: scope, data flow diagram with trust boundaries, scored STRIDE threats, and prioritized mitigations.
Not for: line-by-line code review (secure-code-review).

## Anchor
Shostack's four questions, in order: what are we working on, what can go wrong, what are we going to do about it, did we do a good job. Focus areas:
- DFD elements: external entities, processes, data stores, data flows
- Trust boundaries: every crossing gets a threat review
- STRIDE per element: entity (S,R), process (all six), store (T,R,I,D), flow (T,I,D)
- Actors: external attacker, low-privilege user, insider, compromised third party
- Ranking: DREAD, then mitigations by priority

## Inputs
System purpose, components, data, deployment, existing controls. If missing, state assumptions and proceed; with no system details, ask at most 6 questions and give a provisional model of at most 6 threats.
If context.md exists, read it first and list what you used under Assumptions.

## Method
1. Scope: in, out, assumptions, assets by sensitivity.
2. Draw the DFD with trust boundaries (Mermaid, template below).
3. Apply STRIDE per element; write the concrete attack path for each threat.
4. Score with DREAD ([scoring.md](references/scoring.md)); number T1..Tn by descending score.
5. Mitigate: specific controls (prevent, detect, respond), one per threat minimum for P0/P1.
6. Validate: every boundary crossing and data store has a threat; list open questions.
7. Self-check: every boundary crossing and data store has a threat; DREAD totals add up; Summary counts match the rows.

## Report
````
# Threat Model: <system>
Scope: <in / out>
Assumptions: <list>
Summary: Critical n | High n | Medium n | Low n | Info n
Coverage: <elements and trust boundaries reviewed / not reviewed>

## DFD
```mermaid
flowchart LR
  U[User]
  subgraph TB1[Trust boundary: internet]
    U
  end
  subgraph TB2[Trust boundary: backend]
    A((API))
    D[(Database)]
  end
  U -->|HTTPS request| A
  A -->|SQL query| D
```

## Threats
| ID | Title | Severity | Location | Evidence | Impact | Fix | Ref | STRIDE | DREAD (each 0-10, total /50) |
|----|-------|----------|----------|----------|--------|-----|-----|--------|------------------------------|

## Next steps
P0 now, P1 30 days, P2 90 days, P3 backlog; open questions.
````
Use the same IDs in the diagram and table.

## Severity
Critical = P0, High = P1, Medium = P2, Low = P3 (DREAD bands in scoring.md). Info = observation, no score: list Info items in one line under the table and count them in Summary.

## Guardrails
- DREAD is subjective: say once that scores rank threats within this model only.
- Cite ATT&CK, CAPEC or CWE IDs only if verified; otherwise mark unverified.
- Count only controls confirmed to exist; name them.
- Do not sum or average totals into a risk number.
- Mark assumptions and anything not analyzed.

## References
- references/scoring.md - before scoring (rubric, caps, tie-break)
- references/ai-llm.md - when the system has an LLM, RAG or agent
- references/usage-guide.md - example prompts
