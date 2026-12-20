# Examples

All examples use generic project names. The two full handoffs include their exact source files, but no generated application. The shorter examples are illustrative and may require you to create referenced files.

## Stable v0.1 examples

1. [Complete New Project handoff](complete-project/README.md) — full source pack, numbered build tasks, acceptance checks and a named refinement sheet.
2. [Hello World](hello-world.awen) — minimal software handoff.
3. [New Project](new-project.awen) — simple website with source authority.
4. [New Project refinement](new-project-refinement.awen) — change to an existing website.
5. [Book](book.awen) — manuscript editing.
6. [Video](video.awen) — short film.
7. [Data](data.awen) — dataset transformation.

## v0.2 release candidate

[Hello World: build, stop, resume](hello-world-v02/README.md) is the shortest complete example, including all sources, a local check and an optional STATE checkpoint.

For richer patterns, [Community Film Catalogue](film-catalogue-v02/README.md) includes a semantic ROOT, three reusable patterns, reference data, a verbatim source, and numbered execution and acceptance steps. Keep the whole example folder together.

## Using an example

1. Copy the chosen root example to `project.awen` in your project root.
2. Create or replace every referenced source file.
3. Remove placeholders and unused sections.
4. Ask the agent to read `project.awen` first.
5. Verify the output against `DONE WHEN`.

For the complete example, follow its own README rather than copying a single file. For an existing project, retain its root `project.awen` and list the refinement sheet as an `AUTHORITATIVE` source. A refinement cannot silently override the root contract. Missing files and conflicting authoritative decisions must be reported.

Awen does not automatically transfer context between agents. Each agent must read the same current repository revision.
