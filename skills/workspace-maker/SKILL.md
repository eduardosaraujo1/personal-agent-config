---
name: workspace-maker
description: Create and scaffold task or feature workspaces composed of Git worktrees, Git submodules, symlinks, directory junctions, and newly initialized Git folders in a completely client- and repository-agnostic way. Make sure to use this skill whenever the user asks to create, set up, or scaffold a workspace, tarefa/ticket folder, or multi-repo working directory—even if they only list repo names, tools, or another workspace to pull in without specifying worktrees, symlinks, or branches.
---

# Workspace Maker

Create clean, isolated **workspaces** for tasks, tickets, or features without assuming any specific client, repository set, tool names, or branch conventions.

A **workspace** is a container directory holding any combination of:
- **Referenced items** pointing to existing local repositories, tools, or *other workspaces* (recursive dependencies) via **Git worktree**, **Git submodule**, **Symlink**, **Directory Junction** (Windows), or **Copy**.
- **Newly initialized items**, such as a fresh Git-controlled folder (`git init`) or an empty directory.

Accept user prompts in any language, and follow the workflow below.

---

## Step 1: Discover the Environment First

Before asking questions or creating anything, inspect the environment so your questions are grounded in what actually exists rather than guesswork:

1. **Locate available sources:** List the workspace root (and any parent or user-specified paths) to see what repositories, tools, and existing workspaces are present. Match the names the user mentioned against real paths to catch typos or missing items early.
2. **Note local conventions (as hints only):** If sibling workspaces exist, observe their naming pattern (for example, `<prefix>-<id>-<slug>`) or how shared tools are linked—use this to offer helpful recommendations, never to silently decide for the user.
3. **Inspect Git state for candidate repos:** Check available branches/default branch (`main`, `master`, `develop`, etc.) and run `git -C <repo> worktree list`. Knowing active worktrees prevents errors from trying to check out a branch that is already checked out elsewhere.
4. **Check OS & link capabilities:** Note whether you are on Windows or POSIX (`ln -s`) so you propose compatible link commands.

---

## Step 2: Clarify Ambiguities (Ask, Don't Presume)

Users often write shorthand like *"Make a workspace for task-123 with api, portal, dev-tools as a symlink, and a git-controlled docs folder"*. Guessing the missing details (such as which branch to fork from or whether `api` should be a worktree or symlink) risks creating the wrong Git history or linking to the wrong target.

Group all unresolved decisions into **one concise round of questions** with clear options and a brief recommendation where discovery supports one:

- **Workspace path & folder name:** Confirm the exact directory name and parent folder (e.g., `task-123` vs. `task-123-short-slug`).
- **Reference mechanism per item:** For every existing item where the user didn't specify *how* to pull it in, ask whether it should be a **Git worktree**, **Git submodule**, **Symlink**, **Junction** (Windows), or **Copy**. (Recommend *worktree* for Git repos the user plans to edit, and *symlink/junction* for shared tools or read-only dependencies.)
- **Git worktree details** (for each worktree):
  - **Base branch or commit** to branch from (list discovered candidates like `main`, `develop`, `HEAD`).
  - **Target branch:** Create a new branch (`-b <name>`) or check out an existing branch.
- **Git submodule details** (if chosen):
  - Whether to `git init` the workspace root itself (required for `git submodule add`).
- **Newly initialized folders** (e.g., a Git-controlled documentation folder):
  - Plain `git init` only, or also configure an initial branch name, `.gitignore`, initial commit, or remote?
- **Recursive workspace dependencies:** If the user pulls in *another existing workspace* as a dependency, ask whether to link that workspace folder directly (symlink/junction) or create worktrees from specific repositories inside it.
- **Conflicts:** If the target workspace folder already exists, a source item is missing, or a requested branch is already checked out in another worktree, surface the conflict and ask how to proceed.

---

## Step 3: Present the Plan & Confirm

Once all decisions are settled, present a compact summary of the exact operations before mutating the filesystem:
- Target workspace path
- Each item's source path, mechanism (worktree / submodule / symlink / junction / init), and branch/target options

Wait for the user's confirmation before running creation commands.

---

## Step 4: Execute Safely

Execute the confirmed plan cleanly:

- **Git worktree:**
  - New branch: `git -C <source-repo> worktree add -b <new-branch> <dest-path> <base-branch>`
  - Existing branch: `git -C <source-repo> worktree add <dest-path> <existing-branch>`
- **Symlink / Junction:**
  - **Windows:** Prefer `New-Item -ItemType SymbolicLink -Path <link> -Target <target>` (or `-ItemType Junction`). If PowerShell symlink creation fails due to permissions, fall back to `cmd /c "mklink /D <link> <target>"` (symlink) or `cmd /c "mklink /J <link> <target>"` (junction, which works without Developer Mode or admin rights). Use relative targets when sibling-relative portability matters and the user agreed.
  - **POSIX (Linux/macOS):** `ln -s <target> <link>`
- **New Git-controlled folder:**
  - Create the directory and run `git -C <dest-path> init` (plus any confirmed initial branch/commit/files).

**Guardrails:**
- Never silently substitute one mechanism for another (for example, copying a folder because a symlink failed) without asking the user first.
- Never run `git push`, modify remote branches, or touch unrelated existing workspaces.
- Never overwrite or delete an existing directory without explicit approval.

---

## Step 5: Verify & Report

After creation, verify that everything actually works:
1. Confirm every directory, symlink, and junction exists and resolves to its intended target.
2. Confirm every created worktree appears in `git -C <source-repo> worktree list` on the expected branch.
3. Confirm newly initialized Git folders have a valid `.git` directory and clean status.
4. Report the created workspace path, each item's resolved target/branch, and any warnings.
