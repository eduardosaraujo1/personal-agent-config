# personal-agent-config

This repository stores global rules and reusable skills for AI coding agents that maintain existing software projects.

Each maintenance task uses its `Tarefa-*.md` document as the shared control file when present. Agents do not create separate `PLAN`, `JOB`, or `DECISIONS` files.

## Layout

- `AGENTS.md` — Global rules (safeguards, verification honesty, local pt-BR Conventional Commits, ad-hoc subagents).
- `available/skills/` — Reusable global skills (symlinked into `installed/` to activate):
  - `task-analysis` — Inspects code (read-only), clarifies requirements with `grilling`, and writes `Análise` (`Situação atual`, `O que precisa ser feito`, `Critérios de Aceite`) in `Tarefa-*.md` (or concisely in-conversation when ad-hoc).
  - `task-implement` — Implements from `Análise`, runs technical tests, creates local pt-BR commits, updates `Solução`, and writes initial `# Testes` cases for quick developer OK.
  - `task-verify` — Runs fast automated checks, prepares data and a manual checklist with `hitl-testing`, and records verified results in `# Testes`. Stays read-only on app code by default when a check fails.
  - `tarefa-docs` — Format and editorial rules for `Tarefa-*.md` (output in pt-BR).
  - `hitl-testing` — Split verification between fast agent CLI checks and concise human UI checks.
- `installed/` — Active skills discovered globally by harnesses (symlinks to `available/skills/` plus third-party skills such as `grilling`, `ponytail`, `skill-creator`).

## Workflow

### Full process (three phases)

1. Open a session with the `task-analysis` skill and `<TAREFA_PATH>` (or an ad-hoc request). Confirm the `Análise`.
2. Open a fresh session with the `task-implement` skill and `<TAREFA_PATH>`. Approve the brief plan, review the code and commits, and give a quick OK on the proposed `# Testes` cases.
3. Open a fresh session with the `task-verify` skill and `<TAREFA_PATH>`. Run the manual checklist and report results so the agent updates `# Testes`.

Fresh sessions keep context clean. Each phase ends with a soft stop, so you can instruct the same session to continue into the next phase when the task is straightforward.

### Light process

For small, local, unambiguous tasks, use a single session to inspect, plan briefly, implement, verify, and update `Tarefa-*.md`.

### Pivots and resume

- **Big pivot:** Stop, update `Análise` with a new dated H2 entry, and get approval. Start a fresh `task-implement` session by default, or continue in the same session if you prefer. Ask the agent to collapse dated entries whenever you want a single merged entry.
- **Resume midway:** Open a session and point the agent to `Tarefa-*.md` plus Git state (`git status`, `git log`, `git diff`).

## Next steps

- Evaluate ASD-STE100 writing style for `AGENTS.md`, skills, and `Tarefa-*.md` documents.
- Revise the repository structure so applying updates to the local machine works with `git pull` (include syncing `~/.claude/CLAUDE.md` and verifying the OpenCode `task` model behavior in `AGENTS.md` H2).
- Revise `AGENTS.md` contents: check which rules belong in skills or role personas instead of global instructions.
