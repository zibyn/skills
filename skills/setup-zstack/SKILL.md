---
name: setup-zstack
description: Initialize a project's GLOSSARY.md from its domain language. Use for /zstack:setup-zstack or when the user asks to create or seed a project glossary.
---

# Initialize the project glossary

## Find the right file

Default to `GLOSSARY.md` at the project root, even when invoked from a subdirectory. Read the project instructions first.

- If the project uses a `GLOSSARY-MAP.md`, follow it to the requested context. Ask which context only if the target is unclear.
- Read any existing target. If it already has entries, report its path and leave it unchanged. Fill an empty glossary in place, preserving its prose and formatting.
- Before creating a file, check whether the project already uses another glossary, including a legacy `CONTEXT.md`. Verify its purpose from the contents. If it serves the same context, report its path and stop to avoid duplicating definitions.

## Seed the vocabulary

Start with the words people use in the README, product docs, UI, public API and the conversation. Follow a representative workflow through the code and tests to check what those words mean. Focus on the roles, objects, events and states that distinguish this project. Leave out generic programming terms and implementation details.

Choose one preferred name per concept. Mark an observed alternative with `_Avoid_` only when it means the same thing. Test apparent synonyms against a concrete case. If a reservation can expire without a pickup, those terms need separate definitions.

When two sources disagree or a word has several plausible meanings, show the conflicting uses and ask a focused question. Write the settled terms now and keep unresolved ones out of the file.

## Write and verify

Write only the target `GLOSSARY.md`. Use the project's documentation language. For a new file, give the project or context name, a brief description of its scope and a language section. Keep each entry on one line, with a short definition that distinguishes the concept from related ones. Bold references to other entries.

```md
# Equipment rental

Members reserve equipment and collect it at a branch.

## Language

- **Reservation** — A member's claim on equipment for a future rental period. _Avoid_ booking.
- **Pickup** — The handover of equipment to the member who holds the **Reservation**.
```

Omit `_Avoid_` when there is no known alternative. If nothing is settled yet, create just the headings and any known scope. Never copy sample terms into the project.

Read the result back. Check each entry against project evidence and check for duplicate meanings. Report the path, whether the file was created, filled or unchanged, how many terms were added and any unresolved questions.
