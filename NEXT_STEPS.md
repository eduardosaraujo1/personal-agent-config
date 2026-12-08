# Next steps: agent workflow redesign

Start here when you come back to the redesign. The full background (evidence, sources and the reasoning behind each item) is in [work/initial_context.md](work/initial_context.md).

## Done

- **Test subagent:** `AGENTS.md` rule A2. Offered once per task at the first verification step. It only runs checks and reports; it doesn't edit, fix or commit.
- **Documentation subagent:** `AGENTS.md` rule A3. Offered for every task once the developer confirms the code works. It loads `t2s-documentacao-tecnica` and gets PLAN + JOB (full process) or a summary from the main agent (light process), plus the diff.
- **Vendor-agnostic model choice:** `AGENTS.md` rule A1. The main agent asks which model to use and lists the ones the harness can actually run. This **replaces** the earlier idea of a fixed `.claude/agents/test-runner.md` with `model: sonnet`.
- **Subagent questions:** `AGENTS.md` rule A4. Subagents return their questions as plain text. The main agent relays them and continues the same subagent with the answers.

## Open items, in suggested order

### 0. Rethink PLAN-DECISION-JOB separation

Analyze your current workflow to go from a maintenence request into a finished result. Analysis/Grilling, Implementation and **Test cases** should be done by the same agent. However to prevent implementation details from bleeding into the final documentation, a separate agent will document the results. This means the first agent needs to document the analysis (currently that's PLAN.md) and the ... no if there is grilling then old context might get in the way of the implementation. I need to rethink this.

This new workflow means rethinking the PLAN-JOB-DECISIONS architecture and the available skills. 

After this step, the dependencies below may actually change!

### 1. JOB vs no-JOB for the doc writer

DEPRECATED IF THE REPLAN REMOVES THE PLAN-JOB-DECISIONS ARCHITECTURE!

A3 currently passes JOB because there was no time to test without it. Run the test on 2–3 finished features, including one that spanned a pivot:

- **A:** brief = PLAN + JOB + diff (the current A3).
- **B:** brief = PLAN + DECISIONS + diff + commit history, no JOB.

Compare factual errors, missing "why", and the fixes you had to make. If B holds up, drop JOB from A3, and decide whether JOB is still needed for resuming sessions (`skills/persisted-plan/SKILL.md` §5). If B falls short, the fix is probably logging more in DECISIONS during the work.

### 2. Handling big pivots

Depends on item 1. Ideas not yet decided (see "Handling big pivots" in the context file):

- commit once per acceptance criterion so dropped work can be reverted cleanly;
- start a fresh session after a big pivot;
- when a feature spans a pivot, give the doc writer both PLANs plus the relevant DECISIONS entries.

### 3. Advisor pattern

Still has open questions:

- Does the scan-and-confirm step need the strongest model, or can a cheaper main model with a strong advisor restate requirements well enough?
- Is the advisor available on your plan and provider? It needs the Anthropic API (or Anthropic-managed cloud), not Bedrock.
- Do triggers written in `AGENTS.md` actually change when it is called? Claude Code has no setting to force or cap calls.
- Subagents inherit the configured advisor. Should the test subagent use it, and can it be turned off per subagent?
- How will cost and quality be compared? Proposal: same tasks, compare `/usage` totals and rework.
- How does this fit the vendor-agnostic rule A1?

Draft rule and triggers are in the context file.

### 4. Approved but not yet written into the rules

- **Every developer answer goes into the PLAN**, split into two sizes. Small: the answer sharpens a criterion and conflicts with no written code; add a note and continue. Large: features change, the architecture changes, or a criterion that code depends on changes; stop, update the PLAN, wait for approval. When unsure, treat it as large. `persisted-plan` §5 covers this only partly.
- **No "Dropped" section in the PLAN:** dropped features and the reason go in DECISIONS. Check that `persisted-plan` says this explicitly.

### 5. Workflow steps and context map

Confirm or correct the draft "context each step needs" table in the context file, now that A2 and A3 exist. Decide whether the steps belong in `AGENTS.md`.

### 6. Scout subagent (optional skill)

Possibly add it as an optional skill, for when a scan would fill the main context. It returns file paths and line ranges, not explanations. Low priority: built-in explore agents already cover code search.

### 7. Housekeeping

- `~/.claude/CLAUDE.md` holds an **older copy** of `AGENTS.md`, from before the rule IDs and the `persisted-plan` skill. Sync it, or point it at this repo.
- Check the OpenCode hypothesis in `AGENTS.md` H2: how the `task` tool chooses a subagent's model, and whether a subagent can be continued.
- Delete `work/initial_context.md` once everything in it has been resolved or moved into the rules.
