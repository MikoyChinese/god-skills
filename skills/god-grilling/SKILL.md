---
name: god-grilling
description: Relentlessly interview the user to sharpen a plan or design in a codebase while maintaining the project glossary and recording durable architectural decisions. Use when an idea is unclear, needs stress-testing, or the user asks to be grilled.
---

# God Grilling

Interview the user relentlessly until both sides share a precise understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

## Interview in rounds

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled — the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Each question should be formatted like so:

```markdown
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Each round the user answers reshapes the tree — settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

## Interview rules

- Give a recommended answer with every question.
- Discover facts from the repository, tools, or other available evidence instead of asking the user. When a frontier question needs a fact, dispatch a sub-agent to find it — a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now.
- Put actual product and design decisions to the user; do not make them silently.
- The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not implement the plan until the user confirms that shared understanding has been reached.

## Maintain the domain model

Read `docs/agents/domain.md` when present. Otherwise infer the conventional layout: a root `CONTEXT.md` and `docs/adr/` for a single context, or a root `CONTEXT-MAP.md` pointing to per-context `CONTEXT.md` and ADR directories.

Create domain files lazily, only when there is something resolved to record.

During the interview:

- Challenge language that conflicts with the existing glossary.
- Replace vague or overloaded words with a proposed precise canonical term.
- Invent concrete edge cases that test boundaries between domain concepts.
- Cross-check factual claims against code and surface contradictions.
- Update the relevant `CONTEXT.md` immediately when a term is resolved; do not batch updates.

Keep `CONTEXT.md` a glossary only, free of implementation details, plans, and decisions. Format entries as:

```markdown
# <Context name>

<One or two sentences describing the context.>

## Language

**<Canonical term>**:
<One or two sentences defining what it is.>
_Avoid_: <synonyms the project should not use>
```

Only include project-specific domain concepts, not general programming terms. Pick one preferred word, keep definitions tight, and group terms only when useful.

## Record ADRs sparingly

Offer an ADR only when a decision is all three:

1. Hard or costly to reverse.
2. Surprising without its context.
3. The result of a genuine trade-off.

Place system-wide ADRs in `docs/adr/` and context-specific ADRs in that context's ADR directory. Scan existing files, increment the highest four-digit prefix, and use `<NNNN>-<slug>.md`.

Prefer a short ADR:

```markdown
# <Decision title>

<One to three sentences stating the context, decision, and reason.>
```

Add status, rejected options, or consequences only when they preserve information a future reader genuinely needs.
