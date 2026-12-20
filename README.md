# Awen Lang

**Keep the handoff in the repo, not in the chat.**

Awen v0.2 is the final snapshot of an experiment: could a dedicated assembly sheet help a fresh coding session pick up unfinished work? It made the plan and evidence visible, but on one real handoff a good Markdown brief worked just as well. Both passed all 13 checks with no clarification. See the [project closeout](PROJECT_STATUS.md) for what we tested and what we didn't.

For new builds, use the [Markdown handoff template](HANDOFF-TEMPLATE.md). Keep the goal, authoritative sources, next step and actual verification together. Nothing needs installing. The original language, examples and optional skill remain here for anyone who wants to explore them.

## Try the v0.2 experiment with Codex

Copy the [Hello World folder](examples/hello-world-v02/) into its own local directory and open that copy in Codex. You need Python 3 for this demo, but no Awen plugin or runtime.

**1. Build and stop.** Paste this into Codex:

```text
Read project.awen. Follow step 1 only. Update its STATE with what
changed, what's unverified and the next step. Don't edit the agreed
requirements. Stop after saving the files. Don't commit or push.
```

You should end with a new `hello.py` and a checkpoint pointing to step 2. The acceptance check should still be marked unrun.

**2. Resume without the old chat.** Open a new Codex session in the same copy, with the files still on disk. Paste only this:

```text
Resume from project.awen. Inspect the files before relying on STATE.
Continue from the next pending step and run the required check.
Record the actual result in STATE. Stop for human review. Don't
rewrite a working implementation, commit or push.
```

The second session should verify the exact greeting, write back the result and stop at the review gate. If the files or evidence no longer match the checkpoint, it should recheck rather than claim the previous result still holds.

This is a walkthrough of the preserved format, not a requirement for using Codex or a claim that Awen outperforms Markdown.

## Preserved v0.2 candidate

Start with [Hello World](examples/hello-world-v02/README.md) to build, checkpoint and resume. For a larger fictional example, try the [Community Film Catalogue](examples/film-catalogue-v02/): a full assembly
sheet with nested and ordered pattern application, authoritative and verbatim
sources, a permitted stand-in, human approvals and numbered execution and
acceptance steps. Use the [Awen skill](skills/awen-lang/SKILL.md) as an optional
handoff helper. The [candidate profile](skills/awen-lang/references/v02-profile.md)
documents the example's resolution rules. Start your own handoff with the
[v0.2 template](TEMPLATE-0.2.awen) and use the [v0.2 candidate specification](SPEC-0.2.md) for the rules. See the [original ROOT and Pattern proposal](proposals/awen-0.2-root-and-pattern.md) for the design rationale. [v0.1](SPEC.md) remains the stable specification.

## For AI agents

Start with [`project.awen`](project.awen), the canonical root assembly sheet. [`AGENTS.md`](AGENTS.md) directs agents there; `project.awen` defines the source reading order and authority.

```text
AGENTS.md -> project.awen -> referenced sources -> build
```

Every Awen project keeps `project.awen` at its project root. For the v0.2 candidate, copy [`TEMPLATE-0.2.awen`](TEMPLATE-0.2.awen) to that filename and replace its placeholders. For a stable v0.1 handoff, use [`TEMPLATE.awen`](TEMPLATE.awen). Read `SOURCES` from top to bottom; reading order does not override source authority. Multiple `.awen` files may exist, but `project.awen` remains the root and can reference change/refinement sheets through `SOURCES`.

For tools that do not automatically read `AGENTS.md`, use: “Start with `project.awen` and follow it as the assembly sheet.”

Your job is to preserve a creator's settled intent and turn it into a concise assembly sheet or execute an existing assembly sheet with its declared sources. Do not treat Awen as an implementation language or invent unresolved decisions.

## What Awen is

Awen is a lightweight, AI-agnostic handoff format for turning a settled creative synthesis into a precise production brief.

It can describe:

- what is being produced;
- which files are authoritative sources;
- where those files live;
- which existing repository and revision should be modified, when applicable;
- which pre-written content must be preserved verbatim;
- which tools, languages, models or stacks are chosen;
- core user or artifact behaviour that must not be misinterpreted;
- what is required, preferred, avoided or forbidden;
- which temporary seams or substitutes are explicitly acceptable;
- what needs human approval;
- what counts as done;
- optionally, which exact source/repository revision the handoff represents.

Awen does **not** replace programming languages, creative tools, models, agents or production workflows. It sits above them as the assembly sheet.

**Codex is the recommended starting point.** The `.awen` file is plain text, so the project does not depend on the session, a custom Codex plugin, or a particular vendor.

## When it adds value

Use Awen when decisions and source files are spread across several documents, or when an execution agent needs a precise, reviewable handoff. For a small task already clear in a README or agent instruction file, Awen may add no value. It does not provide memory, synchronisation, execution or guarantees against agent error.

## Why it exists

AI-assisted work is fast while ideas are fluid, but the transition from "we know what we want" to "build it" is often lossy. Context is scattered across chats and documents, old ideas survive beside current decisions, and agents are forced to guess.

Awen creates a commit point:

```text
creative workspace
        ↓
settled synthesis
        ↓
project.awen
+ authoritative sources
        ↓
AI / agent / toolchain
        ↓
finished artifact
```

## Core principles

1. **Assembly sheet, not implementation language.** Awen describes the build; normal tools produce it.
2. **AI-agnostic.** The file should remain useful across models and agents.
3. **Human-readable.** Awen uses a small declarative vocabulary and minimal syntax.
4. **Precision over ceremony.** Add only information that removes ambiguity or preserves intent.
5. **Progressive enhancement.** Markdown and ordinary project files remain useful without Awen-aware tooling.
6. **Exact sources and repository context.** Prefer explicit relative paths, roles, authority and existing-repository identity over dumping whole workspaces into context.
7. **Semantic behaviour first.** Describe what the user or artifact must actually experience, not just the technologies involved.
8. **Explicit seams.** If a mock, stub, placeholder or temporary substitute is acceptable, say so. Do not let an agent silently replace real behaviour with a seam.
9. **Human authority.** Approval gates make consequential decisions explicit.
10. **Portable intent.** The same committed synthesis should survive a change of model, agent or production tool.
11. **Roles before vendors.** Recommend tool roles and capabilities by default; lock a named tool or model only when the creator intentionally chooses it.
12. **Deterministic checks first.** Where possible, verify outputs with tests, compilers, schemas, validators and other objective tooling rather than asking an LLM to judge everything.

## More examples

The [complete New Project source pack](examples/complete-project/README.md) includes an assembly sheet, its source documents and a separate named refinement sheet. The minimal [Hello World folder](examples/hello-world-v02/) above is the fastest way to try a handoff.

## Recommended production workflow

Awen deliberately recommends **roles**, not a mandatory tool stack:

```text
creative workspace
      ↓
settled sources + project.awen
      ↓
version control / repository
      ↓
one chosen execution agent or production toolchain
      ↓
deterministic verification + declared human approvals
      ↓
artifact
```

For software, an optional `AGENTS.md` may provide repository-operating instructions to the coding agent. Awen may reference it, but does not depend on it. Heavier specification or planning systems may also be used downstream when a project genuinely needs them; they are not part of the default Awen workflow.

See [`TOOLS.md`](TOOLS.md) for the tool-selection philosophy.

## Repository contents

- [`project.awen`](project.awen) — canonical root assembly sheet, source reading order and authority for this repository.
- [`AGENTS.md`](AGENTS.md) — operating instructions directing AI agents to `project.awen`.
- [`SPEC-0.2.md`](SPEC-0.2.md) — current release candidate specification.
- [`SPEC.md`](SPEC.md) — stable Awen Lang v0.1 specification.
- [`WORKFLOW.md`](WORKFLOW.md) — how Awen fits between creative work and production.
- [`TOOLS.md`](TOOLS.md) — AI-agnostic tool roles, optional integrations and verification guidance.
- [`TEMPLATE-0.2.awen`](TEMPLATE-0.2.awen) — v0.2 candidate starting template.
- [`TEMPLATE.awen`](TEMPLATE.awen) — stable v0.1 template.
- [`examples/`](examples/README.md) — introductory and complete examples across software, book, video and data outputs, including a generic existing-project refinement handoff.

## MVP status

Awen v0.1 intentionally requires **no Awen-specific tooling**. No parser or compiler is required to prove the idea: capable LLMs, agents and production systems can already read the assembly sheet directly.

Tooling should only be added after real use demonstrates that it removes friction or enables deterministic verification.

## Naming

**Awen** is the project. **Awen Lang** is the declarative assembly-sheet language. Files use the `.awen` extension.

## License

Apache License 2.0. See [`LICENSE`](LICENSE).
