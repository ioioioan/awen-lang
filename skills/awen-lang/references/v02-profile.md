# Awen v0.2 candidate profile
This is the portable convention used by the worked example, not a replacement for v0.1.

- Inline ROOT with a path keeps its v0.1 meaning. A bare ROOT header with indented text declares invariant intent. When there is no path declaration, use the directory containing project.awen.
- Resolve named APPLY entries against patterns/<name>.pattern.awen at the project base. Require a matching PATTERN declaration and simple lowercase kebab-case names. Read nested APPLY depth-first in written order. Reject missing or ambiguous patterns and cycles. A repeated reference includes the pattern only once, at first encounter.
- Requirements can be added or tightened without reversing ROOT or an AUTHORITATIVE source. Order never silently overrides a conflicting requirement or approval. Ask for an explicit decision on conflicts.
- Optional APPLY leaves a valid candidate sheet. No semicolon comment syntax is required.
- Numbering is presentation, not a new parser requirement. A dependency or approval gate has to be stated explicitly.
