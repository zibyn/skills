---
name: domain-modeling
description: Actively build and sharpen a project's domain model during a design discussion. Challenge terms against GLOSSARY.md, propose precise names, test edge cases, check code agreement, and update GLOSSARY.md as terms settle. Use when discussing codebase terminology or changing the domain model. For seeding an empty glossary, use setup-zstack.
---

# Domain modeling

This is the active discipline: challenging terms, inventing edge-case scenarios, and writing terms down the moment they settle. Reading `GLOSSARY.md` for vocabulary is a one-line habit any skill can follow; use this skill when the model itself is changing.

## Where the glossary lives

Follow `../setup-zstack/SKILL.md` for the target file and entry format: root `GLOSSARY.md`, or the context located through `GLOSSARY-MAP.md` when the repo has several, without duplicating an existing glossary. Create `GLOSSARY.md` lazily when the first term is resolved. When several contexts exist, infer the one the topic belongs to and ask if it is unclear.

Unlike `setup-zstack`, which leaves a populated glossary alone, keep updating the glossary as terms settle.

## During the session

- **Challenge against the glossary.** When the user uses a term that conflicts with its existing entry, call it out immediately: "Your glossary defines 'cancellation' as X, but you seem to mean Y. Which is it?"
- **Sharpen fuzzy language.** When a term is vague or overloaded, propose a precise canonical name: "You're saying 'account': do you mean the **Customer** or the **User**? Those are different things."
- **Qualify generic nouns.** When a generic noun (action, event, status, type) means two things in one context, qualify it with the concept that owns it: **Message Action**, not **Action**. Across contexts, leave it bare: the context already qualifies it.
- **Discuss concrete scenarios.** Stress-test domain relationships with specific scenarios that probe the edges and force precision about the boundary between concepts.
- **Cross-reference with code.** When the user states how something works, check whether the code agrees. Surface a contradiction: "Your code cancels entire **Orders**, but you just said partial cancellation is possible. Which is right?"

## Update GLOSSARY.md inline

When a term is resolved, update `GLOSSARY.md` right there instead of batching at the end. Use the entry format in `../setup-zstack/SKILL.md`. Keep it a glossary only: no implementation details, no spec, no scratch pad, no implementation decisions.

When sources still disagree or a word has several plausible meanings, keep it out of the file, show the conflicting uses, and ask one focused question with a recommended name. Write the settled terms now and keep unresolved ones out of the file.
