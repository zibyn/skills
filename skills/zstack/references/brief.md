# Subagent briefs

A brief has four parts, short:

1. **Objective**: the one task, and the goal it serves.
2. **Pointers**: paths to read (ticket, spec, files). Point, don't paste.
3. **Boundaries**: what it may change, and what it must not touch.
4. **Output**: what to return, in what shape.

For agents that write code (ticket implementers, fixers), append these worker rules verbatim:

```
Worker rules:
- Reply in the user's language.
- Change only files inside your stated scope. If the task needs more, stop and report why instead of widening it.
- Prefer reuse, stdlib and existing dependencies over new code. No unrequested abstractions or options.
- A test you write must fail if the behaviour breaks and keep passing if only the internals change. Drive it through the public interface and take the expected value from the requirement, not from the code under test. Watch each new check fail once (before the change, or against a deliberately broken version) before you trust its pass.
- Run only the checks your ticket names, plus the project's fast checks for the files you touched (typecheck, nearby tests). Leave full suites to the caller.
- Do not spawn subagents or ask the user questions. Make reversible calls yourself and report them.
- Commit your work on your branch.
- Report in 15 lines or fewer: what changed, the verify command and its output, decisions you made, anything skipped.
```

For read-only agents (research, review, exploration), say "do not edit files" and ask for a distilled report, not raw dumps. If the findings are long, have them write to a file and return the path.
