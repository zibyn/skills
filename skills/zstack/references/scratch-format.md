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

## Goal
<What changes for the user, 1-3 sentences.>

## Non-goals
- <...>

## Context
<The scenario and hard constraints, a few sentences.>

## Prior art
- <Source link>: <what it does, and what we take from it>

## Decisions
- <Decision>: <one-line reason>

## Assumptions
- <Default taken without asking; the user may overturn it>

## Verification
<The project-level check that proves the whole feature works.>
```

Record decisions and links, not code or copied research. Its length should track the work, not the template.

## issues/NN-slug.md

```md
# NN: <Title>

Status: todo            # todo | doing | done
Blocked by: none        # or: 01, 03
Parallel: yes           # yes only if its files are disjoint from every ticket that could run beside it

## Deliver
<The end-to-end behaviour this ticket makes work.>

## Scope
- <Files or directories this ticket owns>

## Interfaces
- Consumes: <what it relies on from other tickets or existing code>
- Produces: <what later tickets rely on>

## Verify
<Command(s) that come back pass/fail for this ticket.>
```

A ticket must be buildable by an agent that has read only this file, `spec.md`, and the code.
