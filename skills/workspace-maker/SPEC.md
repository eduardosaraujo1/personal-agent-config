# Workspace Maker — Specification

## 1. Purpose

Create task/feature **workspaces** on disk in a **client-, repository-, and tool-agnostic** way.

A **workspace** is a container directory composed of:
1. **Referenced items** pointing to existing local repositories, tools, or other workspaces via:
   - Git worktree
   - Git submodule
   - Symbolic link (symlink)
   - Directory junction (Windows)
   - Plain copy (only when explicitly requested)
2. **Newly initialized items**, such as a fresh Git-controlled folder (`git init`), an empty directory, or a cloned repository.

The skill must never hardcode repository names, tool names, branch names, or directory layouts from any specific client or project.

---

## 2. Core Principles

1. **Discover before asking:** Inspect the environment first to find available source repos, tools, existing workspaces, Git branches/worktrees, and OS capabilities.
2. **Ask, never presume:** Whenever the user omits a required decision (e.g., reference mechanism, base branch, target branch name, or initialization details), ask in a concise, grouped round with evidence-based recommendations.
3. **Recursive by design:** A workspace can pull in *another workspace* (e.g., `tarefa-B` referencing `tarefa-A` as a dependency via symlink, junction, or worktree of its sub-repos) without assuming sources are only top-level repositories.
4. **Confirm before mutating:** Present the resolved plan (target path, each item's source, mechanism, and branch/options) and wait for confirmation before creating directories, links, or worktrees.
5. **No silent fallbacks:** Never substitute one mechanism for another (e.g., copying instead of symlinking on a permission error) without asking the user.

---

## 3. Discovery Phase

Before asking questions or running mutations, inspect:
- **Workspace root & sibling entries:** List the parent/root directory (and any user-specified source paths) to match requested item names against real directories/repos and catch typos or missing sources early.
- **Sibling workspaces (optional hints only):** Note naming conventions (e.g., `tarefa-<id>-<slug>`) only to suggest options—never silently apply them.
- **Git state of referenced repos:**
  - Available local/remote branches and default branch (`main`, `master`, `develop`, etc.).
  - Active worktrees (`git worktree list`) to detect if a target branch is already checked out elsewhere (Git forbids checking out the same branch in two worktrees).
- **OS & shell environment:** Detect Windows vs. POSIX to choose compatible link commands (`New-Item` / `cmd /c mklink` vs. `ln -s`).

---

## 4. Clarification Checklist (When Ambiguous or Omitted)

Group all unresolved decisions into a single, decision-oriented round:

1. **Workspace path & name:** Exact directory name and parent folder (e.g., `tarefa-44234` vs. `tarefa-44234-<slug>`).
2. **Reference mechanism per item:** For every existing item the user wants to include without specifying *how*, ask whether it should be a **Git worktree**, **Git submodule**, **Symlink**, **Junction** (Windows), or **Copy** (offer a recommendation based on whether the source is a Git repo or plain folder/tool).
3. **Git worktree parameters** (for each worktree):
   - Base branch or commit to branch from (e.g., `main`, `develop`, `HEAD`).
   - Target branch name: create a new branch (`-b <branch>`) or check out an existing branch.
4. **Git submodule parameters** (if any):
   - Whether the workspace root itself should be initialized as a Git repo (required for `git submodule add`).
5. **Newly initialized folders** (e.g., `"a folder named Documentacao git controlled"`):
   - `git init` only, or also set initial branch name, `.gitignore`, initial commit, or remote?
6. **Recursive workspace references** (if pulling in another workspace):
   - Whether to link the target workspace folder directly (symlink/junction) or create worktrees from specific repos inside it.
7. **Conflict handling:**
   - Target workspace directory already exists.
   - Source item not found at expected path.
   - Requested branch already checked out in another worktree.

---

## 5. Execution & OS Mechanics

- **Git Worktree:**
  - New branch: `git -C <source-repo> worktree add -b <new-branch> <dest-path> <base-branch>`
  - Existing branch: `git -C <source-repo> worktree add <dest-path> <existing-branch>`
- **Symlink / Junction:**
  - **Windows:** Prefer `New-Item -ItemType SymbolicLink` / `Junction`; if PowerShell symlink fails due to permissions, fall back to `cmd /c "mklink /D <link> <target>"` (symlink) or `cmd /c "mklink /J <link> <target>"` (junction, which does not require Developer Mode or elevation). Clarify relative vs. absolute target if relevant.
  - **POSIX (Linux/macOS):** `ln -s <target> <link>`
- **New Git-controlled folder:**
  - Create directory and run `git -C <dest-path> init` (plus any confirmed initial branch/commit/files).

---

## 6. Post-Creation Verification

After executing the approved plan, verify:
1. All directories, symlinks, and junctions exist and resolve to their intended targets.
2. All created worktrees appear in `git -C <source-repo> worktree list` on the expected branches.
3. Newly initialized Git folders have a valid `.git` directory and clean status.
4. Report the exact created structure, commands/paths, and any warnings.

---

## 7. Guardrails & Scope

- **Language:** Write the skill in English for optimal agent performance; accept user prompts in any language.
- **No remote side effects:** Never run `git push`, alter remote branches, or modify unrelated existing workspaces.
- **Idempotency / safety:** Never overwrite or delete pre-existing directories without explicit user approval.
