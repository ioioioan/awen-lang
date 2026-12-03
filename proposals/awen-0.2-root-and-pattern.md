# Awen Lang – Root & Pattern Extension (Draft Mini-Spec v0.2)

**Status:** Parked proposal for future work, 3 December 2026. Non-normative; not a release or authorisation to resume development. The existing v0.1 specification remains canonical.

This is a proposed lightweight, backward-compatible evolution of Awen’s current style. It keeps the language human-readable, declarative, and free of heavy syntax while making the generative structure explicit.

## Core Concepts

- **ROOT** — The stable semantic core of what is being produced. It answers: “What is the essential intent that should remain recognizable across realizations?”
- **PATTERN** — A reusable realization frame. It supplies the systematic structure (constraints, preferences, approval rules, seams, etc.) that turns a ROOT into a concrete production contract.
- **APPLY** — The operator that binds one or more patterns to a root.

A complete assembly sheet normally contains exactly one semantic ROOT and zero or more APPLYed patterns, plus any project-specific declarations.

## File & Naming Conventions

- `project.awen` remains the canonical root entry point.
- Reusable patterns live in files named `*.pattern.awen` or inside a `patterns/` directory.
- A pattern file begins with the `PATTERN` keyword.

## Syntax

### 1. Root section (recommended in every project sheet)

```awen
ROOT
  <free-text description of the invariant core intent>
  <optional additional clarifying sentences>
```

### 2. Pattern definition

```awen
PATTERN <name>

; any normal Awen sections may appear here
REQUIRE
  ...

PREFER
  ...

APPROVAL
  ...

SEAMS
  ...

DONE WHEN
  ...
```

### 3. Applying patterns

```awen
APPLY <pattern-name>
APPLY <pattern-name> <another-pattern>
```

Multiple APPLY lines (or multiple names on one line) are allowed.
Later declarations in the project sheet may add to or tighten constraints; they should not silently contradict an applied pattern without an explicit override note.

### 4. Full project sheet shape (recommended order)

```awen
AWEN 0.2

PROJECT <name>
OUTPUT <short description>

ROOT
  <core intent>

APPLY <pattern> ...

SOURCES
  ...

; project-specific additions or tightenings
REQUIRE
  ...

PREFER
  ...

APPROVAL
  ...

SEAMS
  ...

DONE WHEN
  ...
```

## Semantics (lightweight rules)

1. The ROOT is authoritative for the essential meaning. Patterns and later sections realize and constrain it; they do not replace it.
2. Applied patterns are included in the order they appear.
3. Project-level sections after APPLY may:
   - Add new items
   - Tighten existing constraints
   - Add higher-priority approval requirements
4. Conflicting declarations (especially between patterns or between a pattern and the project sheet) should be surfaced by the agent rather than silently resolved.
5. A sheet with no APPLY is still valid (pure concatenative / ad-hoc style).
6. A pattern may itself APPLY other patterns (simple composition).

## Minimal Examples

**Pattern file** (`patterns/standard-feature.pattern.awen`):

```awen
PATTERN standard-feature

REQUIRE
  accessible keyboard interaction
  preserve existing user flows where possible

PREFER
  progressive enhancement
  CSS OVER JavaScript

APPROVAL
  HUMAN database schema changes
```

**Project sheet** (generic example):

```awen
AWEN 0.2

PROJECT Film Catalogue
OUTPUT film search feature

ROOT
  Add reliable title search for published films
  while preserving the existing discovery experience

APPLY standard-feature

SOURCES
  PRODUCT  ./docs/product.md  AUTHORITATIVE
  SEARCH   ./docs/search.md   AUTHORITATIVE

REQUIRE
  search published films by title

DONE WHEN
  search returns matching published films
  existing tests pass
```

## Design Goals Preserved

- Still pure text, easy to read and write
- No new punctuation-heavy syntax
- No runtime or vendor dependency
- Works with any capable agent
- Existing v0.1 sheets remain valid (design objective, pending compatibility review)

This keeps Awen’s “assembly sheet” character while giving it a clearer generative morphology: a stable root realized through reusable patterns, with ordinary concatenative additions still available for project-specific needs.

---

## Open questions for a future v0.2 review

These are review notes, not adopted language rules.

1. **ROOT compatibility:** v0.1 already defines top-level `ROOT .` as the base for relative paths. The proposed block form must coexist with this or use a distinct keyword. Preserve existing source and repository path resolution, including referenced refinement sheets.
2. **Pattern resolution:** define deterministic local name-to-file resolution, missing and ambiguous names, relative path scope, nested composition, cycle detection and repeated application.
3. **Authority and overrides:** reconcile explicit override notes and ordered inclusion with the existing v0.1 conflict rules, human approval and source authority. Order alone must not silently override a requirement.
4. **Syntax consistency:** semicolon-prefixed comments in the draft examples are illustrative; v0.1 intentionally avoids semicolons and has no defined comment syntax. Decide whether comments need formal support at all.
5. **Evidence of utility:** compare plain v0.1 sheets against pattern-based sheets in representative production handoffs before promoting this proposal. No parser, compiler, runtime or package manager is implied.

No existing specification, template, website or implementation is changed by this draft.
