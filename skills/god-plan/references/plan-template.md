# Delivery Plan Template

Use the Core Plan for Standard work. Add the High-Risk Execution Contract only when the selected lane requires it.

```markdown
# Delivery Plan: <Outcome>

## Source Contract

<Link or concise identifier for the owning spec and acceptance criteria.>

## Lane

Standard | High Risk

## Repository Verification

| Purpose | Command | Expected Signal |
| --- | --- | --- |
| Targeted behavior | `<command>` | <specific pass condition> |
| Required static check | `<command>` | <specific pass condition> |

## Slices

### Slice 1: <Observable behavior delivered>

- Blocked by: None
- Acceptance criteria: AC-1
- Likely ownership area: `<module or stable path>`
- Feedback loop: `<targeted command or interaction>`
- Complete when: <independently observable outcome>

### Slice 2: <Observable behavior delivered>

- Blocked by: Slice 1, because <real dependency>
- Acceptance criteria: AC-2
- Likely ownership area: `<module or stable path>`
- Feedback loop: `<targeted command or interaction>`
- Complete when: <independently observable outcome>

## Deferred Work

- <Adjacent work and why it is outside this delivery plan>
```

## High-Risk Execution Contract

Append this section for High-Risk work:

```markdown
## Execution Contract

- Planned at: `<commit>`
- Drift check: `<command scoped to load-bearing paths>`
- In scope: <exact ownership areas or files when necessary>
- Protected: <interfaces, data, compatibility, or files that must not change>
- Load-bearing assumptions:
  - <assumption and how to verify it>

## Step Gates

1. <Step>
   - Verify: `<command>`
   - Expected: <specific result>

## Stop Conditions

Stop and report when:

- a load-bearing assumption is false;
- protected behavior must change;
- material scope expansion is required;
- the drift check shows incompatible changes;
- verification cannot produce a trustworthy signal;
- an irreversible action lacks explicit approval.

## Recovery and Rollback

- <How to return to a known-safe state>

## Independent Review

- <Contract, security, data, compatibility, or operational axes requiring fresh review>
```

Do not add generic stop conditions or exact file lists that do not control a real risk.
