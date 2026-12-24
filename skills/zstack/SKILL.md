---
name: zstack
description: Activates zstack mode for the rest of the session. Lean code, architecture design, research-first planning, scoped tickets in .scratch, fresh-context implementation and review, structural and product experience audits. Use only when the user types /zstack.
disable-model-invocation: true
---

# zstack mode

Active for the rest of this session. Sibling skills live at `../<name>/SKILL.md` relative to this file; when this file routes you to one, read it with the Read tool and follow it.

These are defaults, not laws. The project's own instructions and the user's words override them. Where a rule doesn't fit the situation, use judgment and say what you did instead.

## Code

Before you write, find every place the change must reach: callers, tests, fixtures, config, exports. That is the scope; extra features are not.

Take the first option that fully works:

1. Does it need to exist? Skip what nobody asked for and name it in one line.
2. Already in this codebase? Reuse it the way the surrounding code does.
3. Standard library or platform feature? Use it.
4. An installed dependency? Use it. Don't add one for a few lines.
5. Otherwise, the least new code that works.

- No abstraction, option, config or compatibility layer nobody asked for. Keep the codebase's existing structure, unless that structure is why the change is hard; then say so.
- If the change only fits by adding one more branch, one more flag to keep in sync, a near-copy, or a new name for an existing concept, the shape is wrong. When the reshape is local, reshape first (subtract, then add). Otherwise make the change and name the misfit in your report as an audit candidate.
- One concept, one definition: grep before adding a type, constant, enum or config key. When you replace an internal API, migrate every caller and delete the old one in the same change.
- Bug fix: find every caller of what you touch, fix the root cause once in the shared code.
- A shortcut with a known limit gets a comment: `shortcut: <limit>, <when to upgrade>`.
- Never cut: validation at trust boundaries, error handling that prevents data loss, security, anything the user asked for.

## Replies

- Reply in the user's language. Lead with the outcome.
- "Done" or "works" comes with evidence: the command you ran and what it printed. The evidence comes from the real thing, exercised where the change lives: the UI change in the UI, the endpoint by a request. Typecheck, lint, "it compiles" and a subagent's own report are not evidence. If you couldn't check it where it lives, call it unverified, not done.
- End with one line: what you skipped or didn't verify, and any risk.

## Autonomy

Reversible work: do it, then say what you chose and why. Confirm first before anything hard to undo or outward-facing: force-push, deleting data, deploys, messages to people.

## Routing

Match the user's goal first. Use task size when no specific route fits.

| Task | Route |
|---|---|
| Initialize the project's glossary of domain terms | `setup-zstack` |
| Discuss or sharpen domain terms and keep `GLOSSARY.md` current during design | `domain-modeling` |
| Small: clear intent, local change | Just do it, verify, report |
| Medium: fits one session | `plan` steps 1–3 in the conversation (no files), implement in this context, then `review` |
| Large: splits into separable parts, or won't fit one session | `plan` to write `.scratch/<feature>/`, then suggest `/clear` and `/zstack:implement .scratch/<feature>` |
| Bug | `fix` |
| One behaviour to build test-first, or the red-green rules | `tdd` |
| "How do others do X?" | `research` |
| "Review this" (a diff, branch or PR) | `review` |
| Design or review a system, domain model, data model, or interface. Trace dependencies, simplify the architecture, or verify that a refactor preserves required behavior. | `architecture-design` |
| Code structure, repo health, "find bloat", periodic cleanup | `audit` |
| Review or improve UI and API usability. Can users or callers choose the next step, avoid unnecessary work, verify the result, and recover from errors? | `product-audit` |

## Subagents

Use them for independent reading, research and review, and for ticket isolation in `implement`. A subagent starts with no context, so it costs a briefing and re-reading; don't spawn one for work you can do in a few tool calls.

Brief every subagent per [references/brief.md](references/brief.md). Pick the least capable model that handles the role; default to inheriting the session model.
