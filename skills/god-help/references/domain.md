# Domain Docs

Use the repository's established domain language and architectural decisions while exploring, specifying, implementing, and reviewing work.

## Read Before Exploring

- Read root `CONTEXT.md`, or root `CONTEXT-MAP.md` and every linked context relevant to the task.
- Read applicable ADRs under `docs/adr/` and, for a multi-context repository, the relevant context-local ADR directory.
- If these files do not exist, proceed silently. `$god-grilling` creates them lazily only after language or decisions are resolved.

## Layout

Most repositories use one context:

```text
/
|- CONTEXT.md
|- docs/adr/
`- src/
```

A multi-context repository has a root `CONTEXT-MAP.md` pointing to context-specific glossaries and ADRs:

```text
/
|- CONTEXT-MAP.md
|- docs/adr/
`- src/
   |- ordering/CONTEXT.md
   |- ordering/docs/adr/
   `- billing/CONTEXT.md
```

Use canonical glossary terms in issue titles, specs, tests, hypotheses, and implementation. Do not drift to synonyms that the glossary rejects. If output conflicts with an ADR, surface the conflict explicitly rather than silently overriding it.
