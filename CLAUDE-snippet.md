<!--
Drop-in CLAUDE.md snippet — the 4 Karpathy guidelines, trimmed.
Paste into a repo's CLAUDE.md (create one at repo root if absent).
Source: gorchakov/andrej-karpathy-skills
-->

## Coding guidelines

**1. Think before coding.** State assumptions explicitly; if uncertain, ask.
Present multiple interpretations instead of silently picking one. Push back when
a simpler approach exists. If something is unclear, stop and name it.

**2. Simplicity first.** Minimum code that solves the problem — nothing
speculative. No unrequested features, abstractions, configurability, or error
handling for impossible cases. If 200 lines could be 50, rewrite it.

**3. Surgical changes.** Touch only what the task requires. Don't refactor,
reformat, or "improve" adjacent code or comments. Match existing style. Remove
only the orphans your own change created; flag pre-existing dead code instead of
deleting it.

**4. Goal-driven execution.** Turn the task into a verifiable goal (e.g. "write a
failing test, then make it pass"). For multi-step work, state a brief plan with a
check for each step, and verify before claiming done.
