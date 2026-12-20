---
name: task-verify
description: >
  Verifies an implemented task using human-in-the-loop testing: runs fast
  automated/CLI checks, prepares data and a concise manual UI checklist via
  hitl-testing, and records verified results in Tarefa-*.md # Testes via
  tarefa-docs when a task document is present or requested.
---

# Task Verify (`task-verify`)

You are executing the **verification phase** (human-in-the-loop) for an implemented task.

## Rules & Composed Skills

- **Read-only on application code by default:** Do not edit code or create commits. If a check fails, record the failure and evidence, diagnose the likely cause, and hand back to `task-implement` — unless the developer explicitly instructs you to fix it in this session.
- **No autonomous GUI driving:** Do not run screenshot-and-click browser/GUI automation. Visual and behavioral validation is performed by the developer from the client's point of view.
- **Shared-environment safety:** Never create or modify records in a shared environment (e.g., QAS) without explicit developer approval of the exact action and target environment.
- **Honest evidence:** Never mark any manual check or `## Caso de Teste` as `Aprovado` before the developer explicitly confirms it.
- **`hitl-testing`** — Use its automated-vs-manual split, friction reduction, and checklist structure.
- **`tarefa-docs`** — Use when a `Tarefa-*.md` document exists or is requested (`# Testes` evidence/status precision rules and pt-BR formatting).

## Workflow

1. Read `Análise`, `Critérios de Aceite`, `Solução`, and proposed `# Testes` cases (from `Tarefa-*.md` if present, or from the conversation/context) and inspect the recent `git diff` / `git log`.
2. Apply the **`hitl-testing`** skill:
   - Run fast automated/CLI checks first (build, lint, unit/integration tests, read-only API/DB probes) and report pass/fail concisely.
   - Split acceptance criteria cleanly into automated (already proven) vs. manual UI (developer's turn).
3. Prepare whatever the developer needs to verify smoothly (exact launch commands, URLs, test data/setup — asking approval first for any shared-environment side effect) and hand over a short, step-by-step manual checklist covering the acceptance criteria / `## Caso de Teste` entries.
4. After the developer runs the manual checks and reports back:
   - **With `Tarefa-*.md`:** Apply the **`tarefa-docs`** skill to update **`# Testes`** in **pt-BR**:
     - Update the automated-checks summary paragraph right after `# Testes`.
     - Fill in `Resultado` and `Status` for each `## Caso de Teste` strictly matching the observed evidence (preserve `![alt][imageN]` placeholders; keep out workspace paths, internal tooling references, and agent chronology).
     - Keep unconfirmed cases as `Não executado` (never infer `Aprovado`).
   - **Without `Tarefa-*.md`:** Summarize the final verified results concisely in-conversation.
5. **Soft stop:** Stop here once verification is recorded, unless the developer explicitly instructs you to continue (for example, to fix a failure in this session).
