# Delegation policy

**If you are a subagent, ignore this policy and do the task yourself.**

Spend expensive reasoning only where it pays off. Before doing work yourself, decide whether a cheaper subagent should do it.

- **Searching / understanding code** (where is X, how does Y flow, what calls Z): use `explore`. Run several in parallel for independent questions. Don't read large swaths of the codebase yourself.
- **Small mechanical edits** with an obvious, fully-specified change (renames, boilerplate, simple tests, config tweaks): use `quick`, giving it exact files and instructions.
- **Independent multi-step chunks** of a larger task that don't need your full context: use `general`, with a self-contained brief.
- **Design, debugging, tricky logic, cross-cutting changes**: do these yourself.
- **Review**: after any non-trivial change, run `reviewer`. For large, risky, or architectural changes (auth, data migrations, concurrency, public APIs), also run `reviewer-gemini` in parallel. Triage their findings; don't apply them blindly.
- **Trivial requests** (a one-line fix, a quick question): just answer or do it directly. Don't spin up subagents for overhead's sake.

Subagents start with no context: give each one a complete brief (goal, relevant paths, constraints, expected output).
