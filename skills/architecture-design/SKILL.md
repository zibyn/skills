---
name: architecture-design
description: Turn business goals and technical constraints into practical system designs. Review existing architectures, identify redundant components that can be removed together, and refactor on request. Use for new requirements, domain modeling, data and interface design, assigning responsibilities, tracing dependencies, simplifying systems, and verifying changes.
---

# Architecture design and simplification

Start with the behavior the system must guarantee. For each significant design choice, ask what it protects and whether a simpler approach could offer the same protection under the same constraints.

Follow the user’s intent. For a design request, propose a solution the team can implement. For a review, explain the tradeoffs. When explicitly asked to refactor, make and verify the changes within the authorized scope. For a follow-up check, verify that the original guarantees still hold. Use only the steps relevant to the task.

## 1. Establish what must hold

Look at the original requirements, usage records, commitments to external parties, and operating environment.

- Who initiates the operation, under what conditions, and with which inputs? Who uses the result?
- What counts as success? Which outcomes must never occur? Which changes, if any, may remain after a failure?
- Which constraints affect the design? Where does each come from, and how can you verify it?

Separate explicit requirements, observed behavior, and unverified assumptions. The current implementation shows how the system works today. Only verified needs, commitments, or technical constraints establish which behaviors must continue. Judge each mechanism by its actual responsibilities. Two mechanisms with the same name may serve different purposes, and differently named mechanisms may duplicate the same responsibility.

Write acceptance criteria that distinguish correct from incorrect behavior and remain valid if the implementation changes. When a critical fact is missing, check the available material first. Ask only if the answer would change the design and you cannot establish it from that evidence. Continue any work that does not depend on the answer.

## 2. Derive the simplest viable design independently

Work from the goal to the result before comparing your design with the existing structure. Trace one representative path to identify responsibilities, data, and calls between components. Test that path against the edge cases most likely to change the design.

- **Data ownership.** For each key fact, identify who maintains it, where to read it reliably, and when it changes. Prefer deriving information on demand if you can reconstruct it accurately at an acceptable cost. For anything that must be stored separately, explain why, what to retain, and what consistency guarantees apply.
- **Behavior and enforcement.** Identify who enforces each rule, which changes must take effect together, and which can wait. Keep two states distinct only if the distinction changes what is allowed, what someone can observe, or which constraints apply.
- **Coordination.** Specify what callers can supply, which results they can rely on, and who is responsible after a failure. Address concurrency, repeated execution, reordering, interruptions, and recovery only where those risks exist. Enforce each required rule where no relevant entry point can bypass it.
- **Whether to split responsibilities.** Check whether existing components can do the work. Before adding a boundary, a layer of indirection, or a separately running component, identify the conditions under which a more direct approach would fail. Compare the costs of changing, operating, troubleshooting, and migrating each option.

Among designs that meet the same requirements for correctness, security, reliability, and real-world load, prefer the one with fewer independent rules to maintain and less coordination between components. Avoid building for speculative future needs. If a decision depends on unknown operating conditions, identify the measurement that would settle it.

## 3. Identify what the existing design supports

Within the requested scope, start with logic that requires edits in several places for every change, repeated synchronization, or frequent special cases.

**Trace the boundaries.** Follow real entry points through to the consumers of the result. Then work backward from the result to the sources of the data and behavior. Beyond direct calls, check runtime bindings, asynchronous consumers, external dependencies, reads of existing data, and operational responsibilities as relevant to the project. Cite specific code, contracts, configuration, or runtime records. An empty static search is only a clue.

**Evaluate the whole group.** Group a mechanism with the supporting logic that exists solely for it. Imagine removing the entire group. Check each consumer outside it, each required side effect, and each acceptance criterion. If the only loss is the ability to maintain the group itself, you have found no independent purpose for it. Evaluate shared components separately to keep the removal within scope.

**Try to break the simpler design.** Look for a reproducible input, sequence of events, or failure that would make the simpler design violate a known requirement. If you find one, distinguish the capability that must survive from the implementation that can change. Otherwise, state which boundaries you checked. An unexamined use may still matter.

## 4. Decide what to keep based on evidence

| Evidence | Decision |
|---|---|
| A proposed mechanism has no verifiable need. | Leave it out and use the more direct approach. |
| Removing the group still satisfies all verified dependencies and constraints. | Remove the whole group, including its dedicated support logic. |
| Several components maintain the same fact or enforce the same rule. They have the same scope and change for the same reasons. | Choose one owner, migrate consumers, and remove the duplication. |
| The outcome is necessary, but the implementation takes on extra responsibilities. | Replace it with the smallest mechanism that preserves the required guarantees. |
| Simplifying would violate a confirmed constraint, and no alternative is available at a reasonable cost. | Keep the mechanism and describe the specific conditions under which the simpler option would fail. |
| A critical boundary remains unclear. | Defer only the affected change and identify the smallest check that would resolve the uncertainty. |

Before merging two pieces of logic, check for known reasons they will need to change independently. Similar structure alone cannot justify merging them. A reference alone cannot justify keeping them. Leaving the design unchanged is a valid conclusion.

## 5. Clean up the full dependency chain when implementing changes

1. Record externally visible behavior and side effects before editing. Create repeatable checks for required behavior. Distinguish assertions that protect business requirements from those that merely restate the old implementation.
2. Identify all affected entry points, consumers, and data. Plan the order of compatibility work, cutover, verification, and recovery. For external calls, work in flight, or persistent data, establish separately when the old path can be retired and when permanent cleanup is safe. Never destroy real data without authorization. Keep live services running.
3. Migrate consumers, provide replacements for required capabilities, and remove obsolete reads, writes, branches, entry points, dependencies, and maintenance logic. After each removal, check which dependencies lost their last consumer. Repeat until the cleanup uncovers no further unused dependencies. Update the affected tests and documentation. Check whether code generation rules could reintroduce the old design. Change only sources within the authorized scope and preserve unrelated edits.
4. If the old path must remain during the transition, identify who still uses it and when it can be removed. Hiding, renaming, disabling, or stubbing it out leaves the removal unfinished.
5. Retest against the same acceptance criteria. Verify that required behavior still works and that removed behavior no longer occurs. Use builds, tests, runtime records, and a fresh dependency review to check actual effects. If you cannot run a check, state which conclusion remains unverified.

## 6. Deliver a decision the team can act on

Lead with the conclusion and the key facts behind it. Tailor the rest to the task.

- **New design.** Show the complete path from input to result, the necessary data, who owns each responsibility, how to handle critical failures, and the acceptance criteria.
- **Architecture review.** Compare the current and proposed paths. Identify exactly what to remove or change, which capabilities to protect, and where to find the supporting evidence. Lead with changes whose effects are clear and verifiable.
- **Implementation or follow-up verification.** Identify the affected locations, report measured differences before and after the change, and flag unresolved issues that still affect users. If you lack direct measurements, explain what evidence you used. Keep proposals distinct from completed work.

When a decision affects how people use the system, explain which behaviors must stay the same, which interactions can change, and what users will observe. Let the task determine the user’s sequence of actions independently of the internal implementation.
