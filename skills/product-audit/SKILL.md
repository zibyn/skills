---
name: product-audit
description: Audit and improve product workflows, information hierarchy, interaction sequences, data entry effort, business terminology, feedback on results, and API usability based on the tasks users and API callers actually perform. Use for design reviews, usability walkthroughs, UX improvements, and retesting after changes.
---

# Product experience audit

Can users and API callers choose the right next step with the information they have at that moment, complete the task, verify the outcome, and recover from errors? Even when they succeed, look for unnecessary effort along the way.

By default, audit the experience and recommend specific changes. When explicitly asked to implement improvements, make changes within the authorized scope and retest. For a retest alone, use the original acceptance criteria and leave the implementation unchanged. Review the UI, the API, or the end-to-end task according to the available evidence. Focus on what affects the goal.

## 1. Let the task set the scope

Start with the task the user specifies. For a broad review, prioritize tasks by actual usage frequency, consequences of failure, and feedback. When evidence is scarce, choose a representative path and state what it covers. Never invent usage figures.

Establish the situation from the perspective of the person or caller doing the work.

- What is their role? What permissions, entry point, and information do they have? How familiar are they with the task, and in what environment do they work?
- What result do they want? How will they know they are done? Which constraints must hold, and which consequences are unacceptable?
- Which decisions belong to this role? Which have already been made? Which can the system handle, and which require someone else?

Derive a reasonable path from those conditions before comparing it with the implementation. Preserve real business requirements. Avoid treating the current menus, data structures, or internal processing order as the user’s task. When the material is incomplete, assess what you can and ask only for the smallest piece of missing information that could change the conclusion.

## 2. Observe the experience before diagnosing the cause

Start at the real entry point. On the first pass, use only cues available to the target role. For an API, rely only on documentation, examples, and responses the intended caller is entitled to access. Record the expected and actual results before inspecting implementation details. If you already know the route, your success cannot establish that a newcomer could find it unaided.

At each key point, record what the user knows, what they must decide, where they can find the basis for that decision, and what happens when they act. Find the first guess, hesitation, repeated entry, lookup elsewhere, or misinterpretation. Separate direct observations from inferences. The materials may establish what an action requires while leaving real users’ understanding, preferences, and the frequency of problems unknown.

In an authorized environment, complete the normal path. Then choose what to test next based on risk. Consider changing a selection, encountering a failure, or recovering from one. Avoid unauthorized effects on real users, data, or external systems. With only static material, give testable conclusions and steps to reproduce or verify them.

## 3. Reorder the task and its information

Map the dependencies between decisions. What must users know first? Which choices change what comes next? What must they compare side by side? Show the information that enables the next decision first. Reveal dependent actions when their prerequisites hold. Keep frequently compared items visible together. For every added step, navigation change, or confirmation, explain which error it prevents or what effort it saves.

For each piece of information, input, action, and message, ask who needs it, when they need it, and what would happen without it. Apply the same test to proposed additions.

| When it matters | How to handle it |
|---|---|
| It affects the current choice or reveals a consequence users need to know in advance. | Show it next to the decision and emphasize what distinguishes the options. |
| It matters only after a prerequisite is met or a later stage begins. | Reveal it then and preserve the context needed to act. |
| Users occasionally need to verify it or trace its history. | Place a clearly labeled link or action beside the relevant item. |
| Reliable information is already available and no user decision is needed. | Have the system supply or derive it. Allow review and correction when necessary. |
| It duplicates other content, serves only another role, or has no verifiable purpose. | Consolidate it, move it to the right role, or remove it. Avoid piling it into secondary menus. |

Give each decision a clear visual hierarchy. Use placement, grouping, spacing, and emphasis to show how elements relate to the task. Highlight the current primary action, give equally important options equal weight, and keep secondary actions near the content they affect.

On the target devices, check reading and focus order, control labels, keyboard or touch interaction, narrow layouts, and nonvisual feedback. Preserve information density that helps with frequent tasks. Decide what belongs on the screen even if you restyle it, collapse content, or split the task into steps.

## 4. Check how actions change the experience

- **Start and progress.** Make it clear which item users are working on, what they can do, and what prerequisites apply. After an action, promptly show what the system accepted, what is pending, and whether they can continue.
- **Changing a choice or going back.** Reassess everything downstream. Keep valid input when reuse is appropriate. Remove obsolete options, messages, and constraints. Decide separately whether to display each value, require manual input, and include it in the submission. Never validate or submit stale values. When the context changes, guard against carrying over information from another record.
- **Failure and recovery.** At the point of failure, explain which step was affected, what has already taken effect, and what the user can do next. Preserve completed work. When the outcome is uncertain, verify it before prompting anyone to repeat an action.
- **Completion.** Match feedback to the user’s ultimate goal. Distinguish work in progress, partial success, and completion. Adapt the next action to the actual result and remove ambiguity that could lead users to repeat completed work.

Check what job each piece of copy does. Use terms the target role recognizes from everyday work. Introduce internal concepts only when users need them to act. If only the consequence matters, state it directly. Temporarily hide supporting text and check whether the path is still clear. If users need lengthy instructions to proceed, fix the structure, labels, or feedback first. Remove repetition and irrelevant disclaimers. Keep information that affects decisions, explains risks, or must be disclosed, and put it before the decision.

## 5. Review the API from the caller’s perspective

When the task involves an API, derive the shortest viable sequence of calls from what the caller already knows. For each required parameter, trace its source, allowed values, default behavior, and dependencies. Check whether callers must guess internal rules, repeat lookups, or coordinate changes the system should handle together.

Can callers use the responses to distinguish business outcomes, locate inputs they can correct, decide whether a retry is safe, and find the final status? For tasks that span interfaces, compare what the UI promises, what the API means, and what actually took effect at each step. One successful request cannot establish that the whole task is complete.

Distinguish missing information, presentation problems, gaps in integration documentation, and missing system capabilities. Check existing capabilities first. Propose a new field, endpoint, or workflow only for a specific remaining obstacle. Account for existing callers. Request count alone cannot justify merging operations. A value’s absence from the screen says nothing about whether the system can safely discard it.

## 6. Improve, retest, and report

Prioritize by actual consequences, who is affected, known frequency, and difficulty of recovery. Group symptoms that share a cause. Distinguish confirmed problems, risks that need testing, and aesthetic preferences. Concluding that no change is needed is valid.

- **UI review.** Lead with the proposed version of the key step. Show the information in order, exact copy, available actions, and what changes after an action. Identify what to remove, what to defer, and what must stay visible together.
- **API-only review.** Give the shortest request sequence the caller can follow, how to interpret the result, and how to recover from failure. Label current capabilities and proposed changes clearly. Never invent API details.
- **Implementation.** Record a baseline before editing. After the change, repeat the key path with the same role, an equivalent starting point, and the same completion criteria. Verify both the visible result and the actual effects. Add checks that would expose the original problem.
- **Human evaluation.** When the answer depends on human judgment, give participants only a role, starting point, and goal. Observe when they first seek help, where they misinterpret the experience, and what convinces them they are done. A simulation cannot establish how real users respond.

Explain only the tradeoffs that matter most to the task. For each important recommendation, give the evidence, the specific change, and an observable acceptance criterion. When a system change is needed, describe the capability users require, known constraints, and the consequences of failure. Omit the audit procedure, subjective scores, and unsupported estimates of improvement.
