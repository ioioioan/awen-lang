# Awen Lang 0.2 release candidate

Awen is a portable assembly sheet for committed production decisions and their exact sources. It is not a runtime, parser, or workflow engine. This candidate adds a semantic core and reusable patterns. [v0.1](SPEC.md) remains the stable specification.

## Start a project

Keep `project.awen` at the project root and declare `AWEN 0.2`. Start from [TEMPLATE-0.2.awen](TEMPLATE-0.2.awen), or start with [Hello World](examples/hello-world-v02/README.md). For more patterns and source types, see the [Community Film Catalogue](examples/film-catalogue-v02/README.md). The examples include their input files, not prebuilt applications.

A bare `ROOT` heading followed by indented text describes the essential intent that must survive changes to its implementation. A project normally has one semantic ROOT. Keep it separate from legacy inline `ROOT .`, which sets a path base. The directory containing `project.awen` is the default base when no inline path is given. Relative paths, including sources referenced by patterns, resolve against the project base. An existing repository's `REPOSITORY ROOT` identifies the checkout to modify; it does not define semantic intent.

## Compose production contracts

```awen
ROOT
  Help viewers find published films by title.
  Draft films must stay outside discovery.

APPLY accessible-catalogue release-checks
```

Pattern files begin with `PATTERN <name>`. Reusable patterns may contain normal Awen sections and APPLY other patterns. APPLY takes one or more space-separated names; a sheet may have several APPLY lines or none.

For this candidate profile, keep one file per name at `patterns/<name>.pattern.awen` under the project base. Use lowercase kebab-case names and match the PATTERN declaration to its filename. Expand nested patterns depth-first, in written order, before the pattern that applies them. Include a pattern only once at the first occurrence. Stop and report a missing or ambiguous pattern, a declaration mismatch, or a cycle before doing dependent work. A project may apply no patterns and still use v0.2.

Patterns turn the ROOT into a concrete contract. Project declarations can add or tighten constraints and approval gates. No pattern, later declaration, or ordering rule silently reverses the ROOT, a requirement, a human approval gate, or an authoritative source. Report genuine contradictions and wait for a human decision; an explicit note identifying a conflict is not approval to bypass it.

## Carry v0.1 forward

| Section | Use |
| --- | --- |
| `PROJECT`, `OUTPUT`, `REVISION` | Identify the deliverable and, optionally, the exact source or repository state. |
| `REPOSITORY` | Identify an existing target and optional pinned base. Report mismatches; do not reset or fetch automatically. |
| `SOURCES` | Read the exact listed paths in order. AUTHORITATIVE sources govern, CONTEXT does not overrule them, and VERBATIM preserves the source exactly wherever used. Escalate missing sources or conflicts. |
| `IMPLEMENTATION`, `STACK`, `TOOLS` | State target paths, deliberate technology choices and needed capabilities only when relevant. |
| `BEHAVIOR`, `REQUIRE`, `PREFER`, `AVOID`, `FORBID` | Separate what users must experience, requirements, preferences, discouraged choices and forbidden changes. |
| `SEAMS` | Name the precise substitute allowed; do not silently substitute for required real behaviour. |
| `APPROVAL`, `NON-GOALS`, `BLOCKERS` | Identify human approval, out-of-scope work and unresolved decisions that must not be guessed. |
| `EXECUTION`, `DONE WHEN` | Use numbered steps and observable checks. State prerequisites explicitly, including which work must stop on a failed check or pending approval. |

Other v0.1 source ordering and conflict rules continue to apply. There is no new grammar requirement for numbering, and this candidate does not introduce semicolon comment syntax. Numbering makes a plan easier to follow; it does not promise identical model outputs. Use objective checks where available and separate locally verified results from release authorization.

## Status and open decisions

The project-local resolution rules above are the [candidate profile](skills/awen-lang/references/v02-profile.md) used for the worked example, not evidence of stable ratification. The [original Root & Pattern proposal](proposals/awen-0.2-root-and-pattern.md) remains the design record. Pattern discovery beyond the local profile, new override or comment syntax, and cross-agent reproducibility remain open; the candidate promises no global registry or tool compatibility.


## Focused handoffs and write-back (optional)

1. Keep the root, requirements, source authority and approval gates visible for every step. In numbered execution, name the source aliases needed for each step (for example, “Use BRIEF”). Read those declared sources in order, including applicable authoritative dependencies and pattern constraints. If you cannot establish which sources govern, resolve the ambiguity before acting; never omit a requirement to fit a budget.
2. When context is tight, work one step at a time, reserve room for tool output and verification, and checkpoint before starting fresh. The host, not Awen, supplies or enforces any token or context limit. Do not silently summarise away governing requirements or verbatim material.
3. If the project opts in with a `STATE` section and local write-back is authorised, update only that section after completing a step or recording a blocker. Keep a compact current snapshot: **Next**, **Changed**, **Evidence**, **Checked against**, **Blocked**. Use observable evidence, mark unrun checks and pending approvals explicitly, and keep history in version control rather than appending a transcript. If the file changed concurrently, reread it and reconcile before writing.
4. On resume, compare the snapshot with the actual checkout and relevant declared sources. Record the revision if known and distinguish uncommitted files from committed evidence. If the revision or relevant inputs changed, verify the affected evidence before continuing. A snapshot is never source authority, proof of approval or authorisation to commit, push or publish.

This is a human-readable convention, not new executable syntax, a required skill or a token manager. Projects with existing `PROJECT_STATE.md` continuity can keep it instead of maintaining two live checkpoints. See [Hello World](examples/hello-world-v02/README.md) for a complete example.
