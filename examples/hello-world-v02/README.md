# Hello World: build, stop, resume

A complete, neutral v0.2 candidate example. No package installation, account or coding-agent integration required; use Python 3 for this example only.

1. Copy this folder and ask your preferred agent to read `project.awen` and perform step 1 only.
2. Let it save the `STATE` checkpoint. Open a fresh session in the same checkout and ask it to continue from `project.awen`.
3. It should inspect the existing `hello.py`, run the byte-for-byte check, then leave the result ready for human review. It must not start over, change the greeting or publish anything.

The folder contains the two declared inputs, not a prebuilt program. See [Focused handoffs](../../SPEC-0.2.md#focused-handoffs-and-write-back-optional) for the optional convention, and [Examples](../README.md) for a larger handoff.
