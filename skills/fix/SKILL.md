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
4. **Verify** with the original repro. If there is a cheap test path at a real public seam, follow `../tdd/SKILL.md`: write the regression test first, run it before fixing, and confirm it fails because of this bug, not for some other reason. Then fix until it passes. Otherwise show the repro's output before and after.
   - No new test beats a bad one: a test that mostly exercises mocks, pins implementation details, or depends on timing or unrelated global state.
   - Never edit a test to match a wrong implementation, or weaken an existing assertion, unless the intended behaviour really changed and you say why.

Report: what was broken, the root cause, the fix, and the before/after evidence.
