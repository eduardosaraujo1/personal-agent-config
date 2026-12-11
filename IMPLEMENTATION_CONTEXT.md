TODO: Ask an agent to implement this output, grilling you on details and asking as many confirmation questions as necessary. There is a lot of conflicting information, as well as open questions, and possibly information that is incorrect (as there was no time to proof-read this file). Hence, the grilling process must be as complete as possible.

Do not be afraid to delete files inside this repo, anything context you need will still be accessible from the main branch or from another worktree.

I'm 90% sure you gotta rewrite AGENTS.md to remove the PLAN-JOB-DECISIONS structure. I have had a great experience using the scope definer, implementer and test-assistant prompts.

# Gold output: redesigning the agent workflow in personal-agent-config

Reading guide: this file lists only the facts that affect the redesign. Dropped ideas, corrections and the history behind each decision were removed. The labels below separate **Decided** (stated by the developer), **Evidence** (seen in files or experiments), **Constraint** (an existing rule that must still hold) and **Open** (needs the developer's decision, so grill on these).

Sources read: `notas.md`, `opiniao-externa.md`, `log/*.md`, `tarefa-samples/Tarefa-4406{7,8,9}.md`, and in the repo: `AGENTS.md`, `NEXT_STEPS.md`, `work/initial_context.md`, and `skills/*` (grilling, hitl-testing, persisted-plan, ponytail, t2s-documentacao-tecnica + references). The repo worktree was clean at reading time. `skill-creator` was not considered: it is a generic tool, not part of the workflow.

---

## 1. Goal (item 0 of NEXT_STEPS)

- **Decided:** Rethink the structure so that:
  1. the **Tarefa-\*.md document is the agents' control/coordination document**, replacing the PLAN-JOB-DECISIONS files;
  2. skill (and agent) names get better;
  3. token usage goes down **without harming correctness**. This replaces the older stance "token reduction is not a hard goal".
- **Decided:** The repo is for agents that **maintain existing projects** (maintenance requests coming from a client).
- **Decided:** The repo is made of `AGENTS.md` (global rules), `skills/` and possibly `agents/` (persona prompts).

## 2. Evidence from the experiment (tasks 44067, 44068, 44069)

Setup: three agents, each started with a short prompt (`log/`), coordinating only through the Tarefa document, with `AGENTS.md` and `t2s-documentacao-tecnica` loaded. No PLAN/JOB/DECISIONS.

| Agent (prompt in `log/`) | What it did |
| --- | --- |
| Analyzer | Read the Solicitação and the code, grilled the developer, and wrote the Análise via `t2s-documentacao-tecnica`. |
| Implementer | Implemented each task from the Análise as **one commit per task** on the current branch, never pushed, asked instead of assuming. Filled in **Solução** (changed files plus any contradiction with the Análise), then wrote the **Testes** cases. |
| Tester | Used the browser skill (Chrome over CDP) to run the test cases on its own, take screenshots and report pass/fail. |

Results:
- **Evidence:** Using the Tarefa as the control document worked for simple tasks: everything was implemented successfully and tokens went down.
- **Evidence:** The documentation came out **too verbose**. The developer's proposed fix is a **"Resumo" (summary) section**.
- **Evidence:** The test cases were **not relevant and too many**, for example 2 cases for a label change (44068), 4 cases for one conditional field (44067) and 3 cases for adding a column (44069). The developer admits part of this is a human failure: the cases weren't reviewed before testing.
- **Evidence:** Autonomous browser testing had **many technical problems and burned a lot of tokens** on a result nobody used: the developer still had to check everything with his own eyes.
- **Evidence:** The browser tests **created real records in a shared environment** (test OS 71801–71803 in the QAS database).
- **Evidence (de facto structure that worked):**
  - Análise is one dated H2 entry with `### Situação atual`, `### O que precisa ser feito` and `### Critérios de Aceite`, so the plan lives inside the Análise.
  - Solução describes the final result and states whether the implementation contradicted the Análise.
  - Testes uses one H2 per case (Fluxo / Esperado / print / Resultado / Status).

## 3. Target workflow: three roles

- **Decided:** Split the work into three roles: **scope-definer**, **implementer** and **test-assistant**. These are working names; the final names are still open (§6).
- **Decided:** Each role starts with a **clean context**. The implementer must not see the grilling and the drafts the developer threw away. That old context could pull the implementation in the wrong direction, which is why the earlier idea of one agent doing analysis, implementation and tests was abandoned.
- **Decided:** The roles hand work to each other **only through the Tarefa document**.

### Scope-definer
- Reads the Solicitação and inspects the repo, then grills the developer until no ambiguity is left (existing `grilling` skill).
- Writes the Análise: current situation, what must be done, and **testable acceptance criteria written from the client's point of view**. Then it stops.

### Implementer
- Starts from the Tarefa only (the Análise and its criteria) and implements the plan.
- **Decided (from the TDD discussion):** the implementer owns the **technical tests** (unit/integration, TDD). It has the context about code edge cases, and the cases can change when the plan changes. **Rejected:** a separate agent writing the technical test suite, because it loses that context and is slow and shallow.
- Records in **Solução** the deviations from the plan and the findings.

### Test-assistant
- **Decided:** Final validation is done **from the client's point of view** (behavior only, no technical knowledge) and **by the human developer**. The developer is "ponytail": lazy and concise.
- **Decided:** The agent **no longer runs autonomous (browser/GUI) tests**. Its job is to **remove obstacles so the human can check for himself**: create test data, insert records, answer questions and so on.
- **Evidence:** The existing `hitl-testing` skill already matches this almost exactly. The agent runs the fast CLI checks (build, lint, tests, API/DB probes), prepares data and commands, and hands over a short manual UI checklist. It never marks a manual check PASS before the human confirms it.
- **Constraint (AGENTS.md S6):** Inserting records or creating data in a shared environment (for example QAS) needs explicit approval of the action and of the target environment.

## 4. Constraints that must still hold

- **AGENTS.md** safeguards stay in force, in particular:
  - S1 (plan and approval gates), S2 and C1 (ask, never presume), S4 (local commits on the current branch, never touch remotes);
  - S6 (side effects), S9 (honest verification), S11 (business rules come from the developer);
  - G4 and G5 (Conventional Commits, messages in pt-BR);
  - the vendor-agnostic choice of model (A1), and subagents asking through the main agent (A4).
- **t2s-documentacao-tecnica** rules about the document stay in force:
  - Google Docs export format: bold H1 sections Solicitação / Análise / Solução / Testes / Homologação / Produção, export escapes preserved, a `**Por**:` line, `::` guide text;
  - changing an H1 or renaming any heading needs approval; new facts go into new **dated H2 entries** instead of rewriting old ones;
  - Homologação and Produção are filled in manually;
  - image placeholders `![alt][imageN]`;
  - test cases are the fewest that cover the acceptance criteria; regression cases only when the developer chooses them;
  - Status follows the evidence and is never "Aprovado" by inference;
  - the document **must not mention workspace files** (PLAN, context files, screenshots folder), and the agent's work history stays out of the final document.
- **Rule carried over from the old design, kept as a principle:** what the developer answers is written into the control document. Small answers (they sharpen a criterion and no written code depends on them) become a note, and work continues. Large answers (features, architecture, or a criterion that code depends on) mean stop, update, and get approval. When unsure, treat the answer as large. The control document states only what must be done: there is no "dropped" list. *(Where this lives now that there is no PLAN is open, see §6.)*
- **Rejected (keep out):**
  - an Opus coordinator deciding from Sonnet summaries;
  - a fixed `test-runner.md` subagent pinned to `model: sonnet` (replaced by A1);
  - the first answer in `opiniao-externa.md` as a whole: an orchestrator `t2s` skill plus t2s-analyze/implement/validate, `## Detalhes da Implementação`, and an agent writing and running a test suite for every acceptance criterion.

## 5. What the redesign makes obsolete or forces to change (impact on the repo)

- `skills/persisted-plan/` (PLAN/DECISIONS/JOB): replaced by the Tarefa as the control document. Remove it or rewrite it.
- `AGENTS.md` **L3** (full process loads persisted-plan) and **A3** (the doc subagent gets PLAN+JOB and runs *after* the code is confirmed) conflict with the new flow, because each role now writes its own section *while* working. **A2** (test subagent) must be reconciled with the test-assistant/hitl role.
- `t2s-documentacao-tecnica` says plans and checkpoints live in internal project records. The Tarefa now **is** the plan, so this needs adjusting, while still keeping the work chronology out of the final text.
- `NEXT_STEPS.md` items **1** (JOB vs no-JOB for the doc writer) and **5** (the context map per step) are deprecated or replaced by this redesign. Item **2** (big pivots) needs a new answer, because the dated H2 entries in the Análise are a natural candidate mechanism.
- `work/initial_context.md` can be deleted once this file has been agreed (NEXT_STEPS item 7).

## 6. Open decisions to grill the developer on

1. **Persona transport:** are the three roles **agent personas** (`agents/*.md`, installable on any harness and giving strong context isolation), **skills** (weaker isolation: they load into the same session unless it is reset), or a hybrid? The external opinion recommended a hybrid: personas for behavior, plus a shared skill as the "contract/schema" of the Tarefa document.
2. **Names** of the roles, the skills and the Tarefa-contract skill. The current skills are `grilling`, `hitl-testing`, `persisted-plan`, `ponytail`, `skill-creator` and `t2s-documentacao-tecnica`. Should the name stay in Portuguese, and should it keep the `t2s-` prefix?
3. **Where the plan lives in the Tarefa:** inside the Análise ("O que precisa ser feito" + "Critérios de Aceite", as in the samples that worked) or in a new `Solução > Plano` subsection (the external opinion's proposal)? Remember that heading changes are protected.
4. **The "Resumo" section** against verbosity: where does it go (a new H1 needs approval in the format), who writes it, and what does it contain? Should the Análise also stop carrying file and line detail that only the implementer needs?
5. **Who writes the Testes cases, and when are they reviewed?** In the experiment the implementer wrote too many and nobody reviewed them. Options: the scope-definer derives them from the criteria, the implementer writes them, or the test-assistant writes them as the hitl checklist. Add a human review gate before testing?
6. **Is there still a separate documentation pass** (A3), or does each role write its own section? Who cleans up the final text (the Resumo, removing implementation detail)?
7. **Light vs full process (L1/L2):** without persisted-plan, is the three-role split always used, or only for the "full" level? What is the light path?
8. **How sessions and handoffs start:** does the human open a fresh session per role, or does a main agent start subagents (A1–A5)? How does an agent resume midway, now that the JOB file no longer exists?
9. **Where developer answers made during implementation are recorded:** a new dated H2 in the Análise, a note in the Solução, or something else? Is the small/large rule kept?
10. **Big pivots:** commit per acceptance criterion? A fresh session after a pivot? A new dated Análise entry?
11. **Global vs role-specific rules:** which parts of `AGENTS.md` move into the role prompts so each role loads fewer tokens? Should a `ponytail`-style posture be the default for the implementer and the reports?

## 7. Parked (not part of item 0)

- Advisor pattern (NEXT_STEPS item 3), with all its open questions about cost, availability and A1.
- Scout subagent as an optional skill (item 6, low priority).
- Housekeeping: sync `~/.claude/CLAUDE.md` with `AGENTS.md`; check the OpenCode hypothesis in H2.
