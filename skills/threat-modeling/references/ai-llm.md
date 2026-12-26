# AI / LLM systems

Add these when the system has an LLM, RAG or agent. Each row is a threat source to place on the DFD.

| Untrusted input or boundary | STRIDE | OWASP LLM Top 10 (2025) |
|---|---|---|
| User prompts, retrieved documents, web pages, tool output (indirect injection) | T, E | LLM01 Prompt Injection |
| Sensitive data in prompts, logs, or cross-tenant retrieval | I | LLM02 (unverified), LLM08 (unverified) |
| Model, plugin or dataset supply chain | T | LLM03 (unverified) |
| Poisoned training or RAG corpus | T | LLM04 (unverified) |
| Model output reaching browser, shell, DB, other agent | T, E | LLM05 (unverified) |
| Tools with broader rights than the user | E | LLM06 (unverified) |
| System prompt exposure | I | LLM07 (unverified) |
| Unbounded tokens, tool loops, cost | D | LLM10 (unverified) |
| No log of prompts, sources, tool calls | R | none |

Confirm IDs at https://genai.owasp.org before citing. Reproducibility is non-deterministic: score by success rate across attempts. Damage depends on tool reach.
