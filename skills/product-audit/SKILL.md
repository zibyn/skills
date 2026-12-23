---
name: product-audit
description: Audit how users and API callers complete a business task. Use for /zstack:product-audit, "it works but it's hard to use", confusing UI flows, hard-to-obtain API inputs, misleading success states, or failure recovery. Suggest improvements by default, implement or retest on request.
disable-model-invocation: true
argument-hint: "[task] [audit | improve | retest]"
---

# Product experience audit

If zstack mode isn't active this session, read `../zstack/SKILL.md` first.

## 1. Define success before inspecting the implementation

- **Audit** by default, including requests for suggestions. Report evidence and proposed changes only. **Improve** only within the scope the user authorized, then retest. **Retest** against the original criteria without making further changes.
- Write test data only in an authorized, isolated environment. Check for real downstream effects such as notifications or charges before acting. If a step is unsafe, stop before it, use existing evidence and say what remains unverified. Redact sensitive values in all evidence.
- Use the task the user named. Otherwise pick one representative journey from the available material and explain why. With nothing to inspect, ask only for what's missing to start (a goal and a screen, API example or runnable entry point).
- State who starts where, what they know, what they need to achieve, which rules must hold, what would prove success and what must never happen. Separate requirements from assumptions. Derive success from the task, never from the implementation. Submitting for approval and obtaining approval can be different goals.

## 2. Walk the task from the outside in

1. **User.** Start at the real entry point. Use only visible cues. Record the cue, action, expectation and result at key steps. Even on success, locate the first guess, system switch, request for help, internal ID lookup or repeated input. Could the product look it up, prefill it or show choices in place? Give people enough context to distinguish similar or high-risk choices. A route in source code proves nothing about discoverability.
2. **API caller.** Start with the caller's own knowledge, public docs and responses. Trace each required input to an accessible source. Check call order, error meanings, safe retries and how to retrieve the result, including when the first response is lost.
3. **Reconcile.** Only now inspect traces, tests or source to explain what happened. Match the UI promise, each API operation and the authoritative business state for the **same task instance**. Correlate requests and retries by redacted identifiers. If the link is missing, leave the outcome open. Distinguish accepted, awaiting approval, partially complete, complete, failed and unknown.

Cover the normal path and the most consequential plausible failure and recovery. After a timeout or ambiguous write, look up the original operation first. Bound the wait and respect polling limits. If the result stays unknown, retry only under a documented safety guarantee, reusing the original idempotency key and payload where required. Otherwise stop and report the gap.

Limit conclusions to the surfaces you can inspect. A missing lookup in a documentation excerpt leaves support unknown. Check for an existing capability before proposing a new API. Label screenshots, execution records, static inferences and human observations separately. Disclose prior implementation knowledge. Never claim a blind walkthrough if you already knew the path.

## 3. Prioritize and design the smallest fix

- Put false success, duplicate writes, data loss and blocked tasks ahead of recoverable friction and wording. Rank by demonstrated impact and reach. Group by supported root cause. Keep hypotheses separate with a concrete check. Don't invent frequency, timing or scores.
- Identify the layer that owns the failure (copy, UI state, client orchestration, API contract or business rule). Explain what to change there and what to preserve. Keep approvals, permissions and compatibility for existing callers. Call count alone doesn't justify merging endpoints.
- Before changing anything, write a **Given / When / Then** for each priority issue, including an observable outcome and forbidden side effects. Choose a task measure such as manual ID lookups or records created per submission. For comprehension or findability, give a human tester the goal without hinting at the path.

## 4. Verify and report

For improvements, reproduce first. Add a regression case, confirm it fails for the observed reason, then make the smallest authorized change. Retest normal and recovery paths from equivalent starting states against the same criteria. If the original baseline is unavailable, report what you can verify now and leave the comparison open.

Lead with whether the task can be completed, the biggest risk and the limits of the evidence. List findings in impact order with an evidence location, consequence, minimal fix, acceptance criteria and status. “No confirmed issues” is a valid result.

Keep proposed, changed and verified work distinct. Report measured before/after differences, remaining gaps and how to roll back any changes. Simulations and automation cannot establish that people understood the flow.
