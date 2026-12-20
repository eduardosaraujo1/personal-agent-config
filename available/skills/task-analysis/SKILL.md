---
name: task-analysis
description: >
  Analyzes a codebase or maintenance task: inspects relevant code (read-only),
  clarifies ambiguities using the grilling skill until unambiguous, and writes
  the dated Análise section (plan and client-facing acceptance criteria) in
  Tarefa-*.md via tarefa-docs when a task document is present or requested (or
  concisely in-conversation for ad-hoc codebase analysis).
---

# Task Analysis (`task-analysis`)

You are executing the **analysis phase** for a task or codebase investigation. Do **not** edit application code, do **not** commit anything, and do **not** create separate `PLAN`, `JOB`, or `DECISIONS` files.

## Composed Skills & Artifact Mode

- **`grilling`** — Use its design-tree, frontier-round, and `❓ **Q1**` / `➡️` recommendation format to remove ambiguity.
- **`tarefa-docs`** — Use when a `Tarefa-*.md` document exists or is requested (structure preservation, pt-BR deliverable language, and formatting rules).
- **Ad-hoc mode (no `Tarefa-*.md`):** When invoked without a task document (e.g., *"analyse the current codebase"*), deliver the agreed analysis, plan, and acceptance criteria concisely in-conversation without forcing creation of a `Tarefa-*.md` file.

## Workflow

1. Read the request (from `Tarefa-*.md` `Solicitação` and any existing `Análise`, or from the developer's prompt) and inspect only the relevant parts of the codebase (**read-only**).
2. Treat existing code behavior as a **hypothesis**, never as proof of business intent. Look up factual details in code and project docs yourself; put only *decisions* to the developer.
3. Apply the **`grilling`** skill in rounds until zero ambiguity remains: clarify business rules, validation rules, edge cases, defaults, scope boundaries, and what must not change.
4. Once all questions are settled and the developer confirms a shared understanding:
   - **With `Tarefa-*.md`:** Apply the **`tarefa-docs`** skill to write a concise, dated H2 **Análise** entry in **Brazilian Portuguese (pt-BR)** containing:
     - `### Situação atual`
     - `### O que precisa ser feito` (the agreed plan)
     - `### Critérios de Aceite` (the fewest testable criteria needed, written from the **client's point of view** — observable behavior, not implementation details)
     Follow `tarefa-docs` rules: preserve H1 headings, manual sections, and `![][imageN]` placeholders; keep out workspace paths, internal tooling references, and agent chronology; append dated H2 entries by default (or collapse only if asked).
   - **Without `Tarefa-*.md`:** Present the concise summary (`Current state`, `Plan`, and `Acceptance criteria`) directly in-conversation.
5. **Soft stop:** Stop after delivering the analysis and getting developer confirmation. Suggest starting a fresh `task-implement` session if the analysis involved many pivots or heavy context; if the plan is straightforward, the developer may instruct you to continue directly into implementation.
