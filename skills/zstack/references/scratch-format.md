# .scratch format

`plan` writes these and `implement` reads them, so keep the shape exactly.

```
.scratch/<feature-slug>/
├── spec.md
├── research.md            # optional, only when research is too long for spec.md
└── issues/
    ├── 01-<slug>.md
    └── 02-<slug>.md
```

Numbers run from `01` in dependency order, blockers first. One ticket per file.

## spec.md

```md
# <Feature>

## Problem
<The problem from the user's perspective, 1-3 sentences.>

## Solution
<What changes for the user, 1-3 sentences.>

## Non-goals
- <...>

## Context
<The scenario and hard constraints, a few sentences.>

## Prior art
- <Source link>: <what it does, and what we take from it>

## User stories
<!-- Optional. User-facing or large features only; skip for internal work. -->
- As a <actor>, I want <capability>, so that <benefit>.

## Decisions
- <Implementation decision, contract or module shape>: <one-line reason>

## Assumptions
- <Default taken without asking; the user may overturn it>

## Test seams
- <Public boundary> — catches <...>; misses <...>. TDD: yes|no (<reason>).

## Out of scope
- <...>

## Verification
<The project-level check that proves the whole feature works.>
```

Record decisions and links, not code or copied research. Its length should track the work, not the template. No specific file paths or code snippets, except a snippet that encodes a decision more precisely than prose (a state machine, a reducer, a schema, a type shape).

## issues/NN-slug.md

```md
# NN: <Title>

Status: todo            # todo | doing | done
Blocked by: none        # or: 01, 03
Parallel: yes           # yes only if its files are disjoint from every ticket that could run beside it
TDD: yes                # overall yes | no (<reason>); per-seam detail below
Seams:
- <Public boundary> — catches <...>; misses <...>. TDD: yes|no (<reason>).

## Deliver
<The end-to-end behaviour this ticket makes work, from the user's perspective.>

## Acceptance criteria
- [ ] <Observable result this ticket must produce>

## Scope
- <Files or directories this ticket owns>

## Interfaces
- Consumes: <what it relies on from other tickets or existing code>
- Produces: <what later tickets rely on>

## Verify
<Command(s) that come back pass/fail for this ticket; name the seam tests when TDD is yes.>
```

One ticket is one vertical tracer bullet: a narrow but complete path through every layer, demoable or verifiable on its own, sized for one fresh context. It is not a layer-by-layer step list.

A wide refactor is the exception: sequence it as expand → migrate batches → contract, one ticket per step, with each batch blocked by the expand and the contract blocked by every batch.

A ticket must be buildable by an agent that has read only this file, `spec.md`, the tdd skill when `TDD: yes`, and the code.
