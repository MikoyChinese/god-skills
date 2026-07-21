# Risk Lanes

Choose the least expensive lane that controls the actual risk. Escalate for uncertainty or blast radius, not task prestige.

## Quick Lane

Use Quick when all of these are true:

- Expected behavior is unambiguous.
- The change is local and easily reversible.
- No security, authorization, data, compatibility, or concurrency boundary changes.
- One developer can implement and verify it in one context.
- Existing checks provide a trustworthy signal.

Examples: copy correction, narrow styling adjustment, explicit config change, mechanical rename with proven coverage, small condition fix with a known regression test.

## Standard Lane

Use Standard when any of these are true and no High-Risk trigger applies:

- New user-visible or API-visible behavior is introduced.
- More than one module or layer must change.
- Requirements contain meaningful choices.
- Work needs multiple independently verifiable slices.
- The task crosses sessions or needs durable coordination.
- New tests or a new behavioral seam are required.

## High-Risk Lane

Use High Risk when any of these are true:

- Authorization, authentication, secrets, privacy, or tenant isolation changes.
- Persistent data, migrations, deletion, financial state, or irreversible operations change.
- Public protocols, schemas, APIs, compatibility guarantees, or rollout contracts change.
- Concurrency, distributed state, recovery, or failure ordering matters.
- A core architecture boundary or high-fan-out module changes.
- The blast radius is large or rollback is difficult.
- A weaker or zero-context executor will implement a complex task.

## Escalation Rules

Escalate immediately when a lower lane discovers a High-Risk trigger, a false load-bearing assumption, or an untestable acceptance criterion.

Do not de-escalate merely because implementation looks easy. De-escalate only when evidence removes the risk, and record that evidence.

## Process Smell Checks

Reduce process when:

- two artifacts restate the same decisions;
- multiple reviewers examine the same axis;
- a plan is longer than the change without controlling a specific risk;
- an agent is created only to summarize another agent;
- a loop has no objective signal;
- human approval is requested for facts the repository already answers.
