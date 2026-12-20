# Project handoff

> Copy this as `HANDOFF.md`. Keep it short. Leave stable repository instructions in `AGENTS.md` and detailed requirements in their source documents.

## Goal

What should be true when this work is done?

## Sources and boundaries

- Link the approved brief, relevant code or design, and the correct branch or revision when it matters.
- State what must not change and what needs human approval. Flag conflicts rather than guessing.

## Steps

1. Describe the next concrete change.
2. State how to verify it: give the command or manual check and the expected result.
3. Record the result and stop at any approval point.

## Checkpoint

- **Next:** The next unfinished step, or who needs to decide what.
- **Changed:** Files or commits worth inspecting.
- **Verified:** Checks actually run and what happened.
- **Not run or blocked:** Anything still unverified, and why.

To resume in Codex:

```text
Read HANDOFF.md and its relevant sources. Inspect the current checkout
and preserve unrelated changes. Start from the next unfinished step.
Recheck stale evidence. Update the checkpoint with what changed and
what you verified. Stop before any action that needs approval.
```
