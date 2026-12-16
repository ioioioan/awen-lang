# Awen Lang 0.2 release candidate

Awen is a portable assembly sheet for committed production decisions and their exact sources. It is not a runtime, parser, or workflow engine. This candidate adds a semantic core and reusable patterns. [v0.1](SPEC.md) remains the stable specification.

## Start a project

Keep `project.awen` at the project root and declare `AWEN 0.2`. Start from [TEMPLATE-0.2.awen](TEMPLATE-0.2.awen), or start with the complete [Community Film Catalogue](examples/film-catalogue-v02/README.md). The latter includes working input files, not an already-built application.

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
