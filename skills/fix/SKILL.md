---
name: fix
description: Fix a bug by reproducing it, narrowing to the root cause with evidence, fixing it once in the shared code, and proving the original repro now passes. Use for /zstack:fix or when zstack mode routes a bug here.
disable-model-invocation: true
argument-hint: "[bug description]"
---

# Fix

If zstack mode isn't active this session, read `../zstack/SKILL.md` first.

1. **Reproduce** it yourself: a command, a test, a script, a request. If it won't reproduce, tighten conditions or add logging until it does. Ask the user only for what you truly can't reach, and say why.
2. **Narrow** it. List the candidate causes, then rule them out with evidence (logs, bisect, a smaller input) rather than reasoning alone. If two fixes in a row fail, the shared assumption behind them is wrong: test that assumption directly.
3. **Fix** the root cause, once, where every caller benefits. Ship only what the evidence justifies; a guard that "might help" is a guess, not a fix.
4. **Verify** with the original repro. If there is a cheap test path, land a regression test that fails before the fix and passes after. Otherwise show the repro's output before and after.

Report: what was broken, the root cause, the fix, and the before/after evidence.
