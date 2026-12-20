---
name: task-implement
description: >
  Implements an approved task analysis or plan: presents a brief implementation
  plan for developer approval, implements in cohesive functional slices, runs
  technical checks, commits locally in pt-BR, and updates Solução plus initial
  Testes cases in Tarefa-*.md via tarefa-docs when a task document is present
  or requested.
---

# Task Implement (`task-implement`)

You are executing the **implementation phase** for a task. Do **not** create separate `PLAN`, `JOB`, or `DECISIONS` files.

## Composed Skills & Artifact Mode

- **`tarefa-docs`** — Use when a `Tarefa-*.md` document exists or is requested (section structure, evidence, pt-BR deliverable language, and formatting rules).
- **Ad-hoc mode (no `Tarefa-*.md`):** When working without a task document, work from the agreed in-conversation plan and acceptance criteria, and provide a concise completion summary in-conversation instead of editing a `Tarefa-*.md` file.

## Workflow

1. Read the approved `Análise` and `Critérios de Aceite` (from `Tarefa-*.md` if present, or from the conversation) and inspect only the relevant code. If resuming midway, also inspect `git status`, `git log`, and `git diff`.
2. **Plan gate:** Before editing any code, present a brief implementation plan (files to touch, approach, risks, verification method, and—for multi-part tasks—the planned incremental commits) and wait for explicit developer approval.
3. Implement **one cohesive functional slice at a time** to satisfy the acceptance criteria, avoiding opportunistic refactors, unnecessary abstractions, and unrelated edits. Keep each slice self-contained and buildable on its own.
4. Write or update **technical tests** for the changed behavior and edge cases as appropriate, and run the project's relevant build, lint, and test commands.
   - **Test commit rule:** Follow the project's documented test rules if defined (e.g., workspace conventions or `AGENTS.md`); otherwise ask explicitly whether technical tests should be committed to the repository or kept uncommitted.
5. **Scope/ambiguity stop:** If you hit an ambiguity, contradiction with the analysis, or scope change, stop and ask the developer. When using `Tarefa-*.md`, record the agreed decision in `Análise` (amending the current entry for minor same-session clarifications or adding a new dated H2 for pivots). Obtain renewed approval if scope, behavior, or architecture changed materially, and suggest a fresh `task-implement` session on a big pivot.
6. After verification passes for each cohesive functional slice, inspect `git diff` and `git status`, stage only that slice's intended files/hunks, and create a local **Conventional Commit in Brazilian Portuguese (pt-BR)** on the current branch before starting the next slice (never push or touch remotes).
7. **Document the delivery:**
   - **With `Tarefa-*.md`:** Apply the **`tarefa-docs`** skill to update `Tarefa-*.md` in **pt-BR**:
     - Fill in **`# Solução`**: concisely describe what was done, list changed files, and explicitly state whether anything deviated from `Análise`.
     - Write the initial **`# Testes`** section: add a brief summary paragraph of automated/technical checks right after `# Testes` (when applicable), and add the **fewest** manual `## Caso de Teste` entries needed to cover `Critérios de Aceite` (no regression cases unless requested; every `Caso de Teste` must include a screenshot placeholder `![alt][imageN]` and `Status: Não executado`).
     - Keep out workspace paths, internal tooling references, and agent chronology.
     - Ask the developer for a quick OK on the proposed `Testes` cases before closing your turn.
   - **Without `Tarefa-*.md`:** Provide a concise handoff summary (changes, checks run, commits created, and suggested manual checks if any) in-conversation.
8. **Soft stop:** Stop here so a clean `task-verify` session can run verification, unless the developer explicitly instructs you to continue. Do **not** run autonomous browser/GUI tests.
