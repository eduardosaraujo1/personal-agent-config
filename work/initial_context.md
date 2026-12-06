# Agent Workflow Redesign: Decisions So Far

Dec 5, 2026 · @Eduardo

**Goal: rethink the current agent workflow to include subagent delegation, and define what context each step actually needs.** Token reduction is not a hard goal. The rule is: don't increase token usage for negligible improvements.

So far one change is approved (a Sonnet test-running subagent) and one rule is settled (every developer answer goes into `PLAN.md`). Document delegation, the advisor pattern and how to handle big pivots are still open.

# Initial premises

The starting point is a single-agent Opus workflow in Claude Code with human approval gates and markdown state files.

**Current setup**

- Almost everything runs in one Opus session. Sonnet is used manually only for tasks that don't need codebase inspection.
- **Approval gate:** on every prompt the agent scans the project, restates what it understood, and waits for approval before touching code.
- **No guessing:** on a conflict or ambiguity, the agent stops and asks.
- **`PLAN.md`:** a high-level plan for larger features: acceptance criteria, key decisions, risks. Not a line-by-line spec.
- **`DECISIONS.md`:** the agent's scratchpad for analysis notes and micro-decisions, so `PLAN.md` stays clean.
- **`JOB.md`:** a detailed handoff file so a fresh session can restart with a clean context.
- **Code first, docs second:** docs are written only after the developer confirms the code works and is lean, in a new session that reads `JOB.md`, the git history and the `documentation` skill.

**The advice that started this**

"Use Opus as coordinator and decision-maker. Have a leaner Sonnet model read the code and give Opus a high-level explanation to decide on."

**What the evidence says**

- No published test covers that exact pattern (Opus deciding only from Sonnet summaries).
- Anthropic's research system (Opus 4 lead, Sonnet 4 subagents) beat single-agent Opus 4 by 90.2% on an internal research eval, but used about 15× the tokens of a chat. It suits breadth-first research, not most coding.
- The advisor pattern reverses the roles: Sonnet executes, Opus advises at decision points. Sonnet 4.6 + Opus advisor scored 2.7 points higher on SWE-bench Multilingual than Sonnet alone, at 11.9% lower cost per task.
- Cognition (Devin) argues that splitting decisions across agents loses context. Multi-agent setups that mostly read are safer than ones that write.

# Improvements considered

## Test-running subagent (Sonnet)

**Approved.** The main agent delegates test suites and linters to a Sonnet subagent that reports failures back. Test output is long, noisy and needs little judgment, so isolating it keeps the main context clean at no cost to correctness.

## Opus decides from Sonnet summaries (the original advice)

**Rejected.** No evidence supports it for coding. Opus would approve plans from a lossy summary, and could not catch what Sonnet left out, such as an invariant or an edge case.

## Scout subagent for discovery

**Possibly added as an optional skill.** It weakens the approval gate: the agent would restate Sonnet's reading, not its own, and conflicts the "no guessing" rule depends on get smoothed over in summaries. Claude Code's built-in Explore agent already covers code search. It stays out of the default workflow. As a skill, use it only when a scan would fill Opus's context, and have the scout return file paths and line ranges, not explanations.

## Doc-writer subagent instead of JOB.md

**Open, needs a test.** A subagent starts with only the brief it is given, like a new session reading `JOB.md`, so token cost is about the same. The real question is whether the diff, `PLAN.md`, `DECISIONS.md` and the commit history can replace `JOB.md` as the brief. If they can't, the fix is logging more in `DECISIONS.md` during work.

## Advisor pattern

**Open, more questions needed.** The advisor sees the full conversation, so it avoids the summary problem. But it must rank at or above the main model:

- **Opus main:** only an Opus or Fable advisor is accepted. This adds an independent check but raises cost.
- **Sonnet main + Opus advisor:** the cost-saving setup, but the scan-and-confirm step would run on Sonnet.

Draft rule: the developer decides *what* to build, the advisor helps with *how*. Draft triggers for `CLAUDE.md`: before presenting `PLAN.md`; before changing a shared interface or departing from the plan; when the same error happens twice; before declaring a task done. Never for routine edits, test runs, docs, or questions about intent.

## Workflow as explicit steps

**Draft.** The steps each agent follows:

1. **Gather requirements:** interview the developer, scan the project, restate understanding. Approval gate.
2. **Plan** (larger features): write `PLAN.md`. Approval gate.
3. **Implement.** Developer answers go into `PLAN.md` (see next item).
4. **Validate:** the test subagent runs tests; the agent checks results against acceptance criteria.
5. **Developer review:** confirm it works and is lean. Approval gate.
6. **Document** from the approved diff.
7. **Close out:** commit and bring `DECISIONS.md` up to date.

## Every developer answer goes into PLAN.md

**Approved.** If the agent had to ask about something, the answer belongs in the plan. This gives the two files clear roles:

- `PLAN.md`: what the developer decided.
- `DECISIONS.md`: what the agent decided on its own.

Changes come in two sizes. **Small:** the answer sharpens an existing acceptance criterion and conflicts with no written code; the agent adds a note to that criterion and continues. **Large:** features are added or removed, the architecture changes, or a criterion that existing code depends on changes; the agent stops, updates `PLAN.md` and waits for approval. When unsure, treat it as large.

## "Dropped" section in PLAN.md

**Rejected.** The plan states only what needs to be done; listing features not to build pollutes it and wastes tokens. An acceptance criterion may say what it excludes. Dropped features and the reason go in `DECISIONS.md`.

## Handling big pivots

**Open.** The last big pivot went like this: the agent finished the original plan into a semi-usable state (removed what was broken, kept what was finished), then a new agent wrote a new plan from scratch. The downside came at documentation: one feature had work split across two plans, so the doc writer needed more context.

Ideas not yet decided: commit once per acceptance criterion so dropped work can be reverted cleanly; start a fresh session after a big pivot so old reasoning doesn't pull the agent back (untested judgment); give the doc writer both plans plus the relevant `DECISIONS.md` entries when a feature spans a pivot.

# Summary and next steps

Two items are approved, three rejected or set aside, and four still open. The next round should turn the draft workflow steps into a clear map of who runs each step and what context it gets.

| Item | Status |
| --- | --- |
| Test-running subagent | Approved |
| Every developer answer goes into PLAN.md | Approved |
| Opus decides from Sonnet summaries | Rejected |
| "Dropped" section in PLAN.md | Rejected |
| Scout subagent | Possibly an optional skill |
| Doc-writer subagent instead of JOB.md | Open |
| Advisor pattern | Open |
| Handling big pivots | Open |
| Workflow as explicit steps | Draft |

**Draft: context each step needs** (to confirm in the next round)

| Step | Runs it | Context it needs |
| --- | --- | --- |
| 1. Gather requirements | Main agent | Developer's request, `AGENTS.md`, codebase scan |
| 2. Plan | Main agent | Approved understanding, scan findings |
| 3. Implement | Main agent | `PLAN.md`, relevant files, `DECISIONS.md` |
| 4. Validate | Sonnet test subagent | Test commands, acceptance criteria; returns failures only |
| 5. Review | Developer | Diff, test results |
| 6. Document | Doc writer (pending test) | Diff, `PLAN.md`, `DECISIONS.md`, commits, `documentation` skill |
| 7. Close out | Main agent | Diff, `DECISIONS.md` |

**Next steps**

- [ ] Give the next session access to the current skills and `AGENTS.md`, so the redesign works from the real files.
- [ ] Run the doc-writer test on 2–3 finished features, including one that spanned a pivot. A: `JOB.md` + new session. B: Sonnet subagent with the diff, `PLAN.md`, `DECISIONS.md`, the current skills and `AGENTS.md`. Compare factual errors, missing "why", and fixes needed.
- [ ] Confirm or correct the context-per-step table above.
- [ ] Write the test-runner subagent definition (`.claude/agents/test-runner.md`, `model: sonnet`).
- [ ] Decide how big pivots are handled, using the doc-writer test results.
- [ ] Explore the advisor pattern with these questions:
  - Does the scan-and-confirm step need Opus, or can Sonnet with an Opus advisor restate requirements well enough?
  - Is the advisor available on your plan and provider? It needs the Anthropic API (or Claude Platform on AWS / Google Cloud Anthropic-managed), not Bedrock.
  - Do triggers written in `CLAUDE.md` actually change when it is called? Claude Code has no setting to force or cap calls.
  - Subagents inherit the configured advisor. Should the test runner use it, and can it be turned off per subagent?
  - How will cost and quality be compared? Proposal: same tasks, compare `/usage` totals and rework.

# Sources

- [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) (Anthropic)
- [The advisor strategy](https://claude.com/blog/the-advisor-strategy) (Anthropic)
- [Advisor tool in Claude Code](https://code.claude.com/docs/en/advisor) (Claude Code docs)
- [Don't Build Multi-Agents](https://cognition.ai/blog/dont-build-multi-agents) (Cognition)
- [How and when to build multi-agent systems](https://blog.langchain.com/how-and-when-to-build-multi-agent-systems) (LangChain)
