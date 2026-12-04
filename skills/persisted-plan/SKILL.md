---
name: persisted-plan
description: Persist and run a full-process engineering task through PLAN, DECISIONS and JOB Markdown files so that agents can work in parallel or resume in a fresh session. Use when the chosen process level is "full", when writing, compacting or updating a PLAN-*.md / DECISIONS-*.md / JOB-*.md, when starting implementation of an approved PLAN, and when resuming work from a JOB file.
---

# Persisted plan: PLAN, DECISIONS and JOB

Use this procedure for full-process work. It adds files on top of the global protocol and never relaxes it: the plan, clarification and approval rules still apply, and these files are created only after the engineering-change approval.

## 1. Working-file convention

Follow the convention recorded under a "Working-file convention" heading in the project's root `AGENTS.md`. If none is recorded, before persisting the first plan, explain this default to the developer and ask whether to adopt it or change it (for example, a different folder):

- `context/` at the project root: an agent-owned working folder, committed with the work it describes.
- `context/PLAN-<title>.md`: one per agreed plan, with `<title>` in short kebab-case. It holds the agreed specification and plan (section 2).
- `context/DECISIONS-<title>.md`: the archive for one plan; holds the code-context index and the history the PLAN must not carry (section 4).
- `context/JOB-<title>.md`: created when implementation starts; the agent's control file (section 5).

Record the outcome under that heading in the project root `AGENTS.md` (creating the file if absent): either "default approved" or the developer's overrides. Once recorded, follow it and do not ask again.

## 2. The PLAN

### Who it is for

`PLAN-<title>.md` is written for a **future agent that starts from zero on the plan but has the code**: it reads the PLAN, inspects the repository itself, then writes the task documentation and implements. The PLAN is also what the developer reviews and approves, so it must stay short enough to review. Every line must state **what** must be true or a decision the developer made. Anything the implementing agent can learn by reading the code (current behavior, file and method locations, how to split the work), and anything that only explains how the current state was reached, does not belong in the PLAN.

### What it contains

Only the current state, in this order:

1. Status, date, process level, and links to the task document, the job file and the decisions file.
2. Goal: the expected flow, stated as the user sees it. When the developer dictated how something must be done (an endpoint, a screen element, a reused module), record it here as a subtopic of the flow it belongs to, not as a separate per-component approach.
3. Closed decisions: one row per decision, stated as a rule, with no history.
4. Testable acceptance criteria, each mapped to a check.
5. Out of scope.
6. Open questions: only the unanswered ones, each with options and a recommendation. Unresolved questions are listed, never silently resolved by assumption.
7. Verification: real commands, environment pitfalls and test data rules.
8. Risks, including any unverified point a decision depends on, labeled as a hypothesis.
9. Constraints for the task document, such as the audience and which references are forbidden.

The PLAN deliberately omits the starting point, the facts needed to implement, the approach per repository or component, and the commit milestones. The code-context index that grounded the decisions goes to DECISIONS; the task breakdown and commit milestones are decided by the implementing agent in the JOB.

## 3. Keep the PLAN compact: rewrite, don't append

- When a question is answered, **move it to "Closed decisions" as a rule** and delete it from the open questions. Do not leave struck-through text, "~~answered~~" markers, or inline answer trails.
- When a decision replaces an earlier one, keep only the current one in the PLAN.
- Remove what a decision made obsolete: old requirements, flows and options that are no longer planned, such as a status or branch that will not be implemented. These details only pollute the implementing agent's context.
- Deduplicate: state each fact in one place and refer to it.
- Keep code evidence out of the PLAN unless a rule cannot be stated without it. The code-context index, large data tables, counts and exploratory queries go to DECISIONS.
- When several decisions have changed, rewrite the whole PLAN; do not patch section by section. Commit the compacted version as its own `docs` commit.

If the developer's answers raise new questions, such as an unclear term, a rule that conflicts with an existing decision, or a design choice the answer depends on, do two things before compacting:

- record them in the PLAN as new open questions, with the evidence that raised them;
- record the conflict explicitly. Never resolve it silently.

## 4. DECISIONS: the archive

`DECISIONS-<title>.md`, next to the PLAN, holds:

- **Code-context index:** the components, methods, queries and line references inspected while the decisions were made, dated. It records the context the decisions took into account and is an optional starting point for the implementing agent, who must still confirm it against the current code.
- Superseded decisions, answered-question history, a dated timeline of decisions, verification snapshots and investigation data.

Say at its top that the implementation does not depend on it: the rules hold as stated in the PLAN. The PLAN links to it once and never depends on it.

## 5. JOB: from plan to tasks

The implementing agent creates `JOB-<title>.md` when implementation starts, after reading the PLAN and **inspecting the code**:

- Derive the task list from the goal, decisions and acceptance criteria, mapping each task to the criteria it covers. Present it to the developer as part of the implementation plan before starting.
- Decide the commit milestones yourself: commits are **incremental**, and each one is a finished, working part of the feature that passes its relevant checks. Never commit half-built behavior to reach a milestone.
- Size tasks so each can be completed and resumed in a fresh session from the PLAN and JOB alone.
- Choose the approach for each repository or component from the code and the repository's conventions. When the code and the PLAN do not settle a choice that affects behavior, contracts, data or user experience, **ask the developer; never presume**. Record the answer in the PLAN as a closed decision.

The JOB holds the task list with each task's status and commits, the current or last task worked on, the next step, and anything needed to resume in a fresh session (branches, test data, environment notes). Update it at each milestone and before ending a session.

## 6. Keep the PLAN honest

When implementation legitimately diverges from the PLAN, stop and propose the update; do not silently edit approved acceptance criteria, and do not leave the PLAN describing behavior the code no longer has.

At the end of the task, reconcile the PLAN with what was built, and in the completion report identify the PLAN and confirm that reconciliation, listing any divergences.
