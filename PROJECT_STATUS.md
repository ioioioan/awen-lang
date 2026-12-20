# Project status and handoff

**Status:** Awen Lang v0.2 is the current release candidate. v0.1 remains stable and compatible.

Awen is a human-readable assembly-sheet convention for passing settled decisions, exact sources, constraints and completion criteria to an AI execution tool. It is not a parser, runtime, memory system or agent orchestration framework.

## Start here

1. Read [README.md](README.md) for the purpose and smallest example.
2. Read [SPEC-0.2.md](SPEC-0.2.md) for language semantics.
3. Copy [TEMPLATE-0.2.awen](TEMPLATE-0.2.awen) to `project.awen` in a new project.
4. Follow [WORKFLOW.md](WORKFLOW.md) for a handoff.
5. Read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing changes.

## Test the candidate

The [candidate specification](SPEC-0.2.md), [ready-to-copy template](TEMPLATE-0.2.awen), and [complete Hello World example](examples/hello-world-v02/README.md) are available for testing. The [v0.1 specification](SPEC.md) and [v0.1 template](TEMPLATE.awen) remain stable.

## What is established

1. The v0.1 vocabulary and repository conventions are documented.
2. Generic illustrative examples are provided.
3. No Awen-specific tooling is required to read the sheets.

## What is not established

1. Better outcomes than agent-native instructions or a clear Markdown brief.
2. Consistent interpretation across models and vendors.
3. Reliable cross-session continuity without a shared, current repository.
4. Production readiness for every domain or existing codebase.

## For future contributors

1. Test with a small reproducible task and publish the results, including failures.
2. Compare against an ordinary README or `AGENTS.md` baseline.
3. Fix contradictions and documentation defects before expanding the vocabulary.
4. Keep examples generic and self-contained.
5. Use numbered steps for sequential tasks and objective checks where possible.
6. Do not imply official endorsement or support from any AI vendor.

Awen is offered for others to use or improve under [Apache License 2.0](LICENSE). No future development roadmap or maintainer commitment is implied.
