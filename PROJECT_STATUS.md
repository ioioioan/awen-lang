# Awen Lang v0.2 closeout

**Status:** v0.2 is the final experimental snapshot, preserved on the review branch. v0.1 remains the stable specification. New builds use Markdown by default. No further work on the format is planned.

## What carried forward

Keep the agreed plan, authoritative sources, next step and actual verification in the repo. A fresh session can inspect that record without relying on the old conversation. The [Markdown handoff template](HANDOFF-TEMPLATE.md) keeps this practice without requiring a new file format.

## What the test showed

Two fresh coding agents received equivalent handoffs for the same unfinished task: completing an offline download checker for the Awen website draft. One read an Awen sheet; the other read a structured Markdown brief. Both passed all 13 independent checks, wrote back their results and needed no clarification. This was one task, not a standalone Codex test or a general benchmark. It demonstrated no advantage over clear Markdown.

## What remains available

- [v0.2 specification](SPEC-0.2.md) and [template](TEMPLATE-0.2.awen)
- [Hello World example](examples/hello-world-v02/README.md) and [Codex walkthrough](README.md#try-the-v02-experiment-with-codex)
- [v0.1 specification](SPEC.md) and [template](TEMPLATE.awen)

## For future contributors

1. Test with a small reproducible task and publish the results, including failures.
2. Compare against an ordinary README or `AGENTS.md` baseline.
3. Fix contradictions and documentation defects before expanding the vocabulary.
4. Keep examples generic and self-contained.
5. Use numbered steps for sequential tasks and objective checks where possible.
6. Do not imply official endorsement or support from any AI vendor.

Awen is offered for others to use or improve under [Apache License 2.0](LICENSE). No future development roadmap or maintainer commitment is implied.
