---
name: research
description: Find how a problem is already solved by official docs, mature open-source projects and standards, and return consensus, divergence and recommendations with links. Read-only. Use for /zstack:research, "how do other platforms do X", or when plan needs prior art.
disable-model-invocation: true
argument-hint: "[question]"
---

# Research

If zstack mode isn't active this session, read `../zstack/SKILL.md` first.

Read-only: no edits to the project, no git writes.

1. Turn the request into one to a few narrow questions, each tied to the scenario that makes it matter.
2. Prefer primary sources: official docs, the source code and design docs of mature projects, specs and RFCs. Blog posts are leads, not evidence. Fetch the page; don't answer from memory.
3. For several independent questions, run read-only subagents in parallel, one question each, asking for a distilled answer with links.
4. Answer in this shape:
   - **Consensus**: what mature solutions agree on.
   - **Divergence**: the options, who uses which, and when each fits.
   - **For us**: the recommendation for this scenario, with reason and alternatives.

   Every claim carries its link. Mark what you couldn't verify.

Keep it in the conversation. Write it to `.scratch/<topic>/research.md` only when it is long or `plan` will build on it across sessions.
