---
name: tarefa-docs
description: Create, review, and update T2S task delivery documentation in Markdown with Analysis, Solution, and Test evidence (documentação de tarefas, Tarefa-*.md, Análise, Solução, Testes, Homologação, Produção, Google Docs, padrão da Tarefa-43648). Use whenever the user asks to document a task or delivery, update a Tarefa file, or prepare task text for Google Docs, even without naming this skill. Preserves approved heading structure and manual sections. Does not apply to standalone READMEs, how-tos, guides, references, internal plans, or publishing directly to Google Docs.
---

# T2S Task Documentation Workflow

Produce delivery documentation useful to other developers: what was required, how the solution satisfies it, and what evidence actually exists. The resulting text must remain self-contained when copied into Google Docs, without access to the chat or the origin workspace.

**Output language rule:** Generate the final document strictly in **Portuguese**, following the exact structure, headers, formatting conventions, tone, and style rules defined in `references/padrao-tarefa.md`. Read `references/padrao-tarefa.md` before writing. The standard is editorial: project names, stack, versions, ports, and commands always come from the current task.

## 1. Inspect and Plan

1. Follow global and repository instructions (including `AGENTS.md` and its approval gates) when present. This skill adds documentation preferences; it never overrides repository rules or grants permission to commit, publish, or execute external actions.
2. Inspect Git status, the existing task document, and only pertinent sources (request, confirmed criteria, READMEs, contracts, code/config, and evidence). Preserve pre-existing work; ask before touching overlapping changes.
3. Identify purpose, audience, destination, and manual sections. Do not re-ask information already provided. Consult old records as context, never as current technical contract.
4. Present a plan before writing, at the level required by applicable instructions. List the sections/subtopics involved, sources to verify, target files, and planned checks. Explicitly separate editorial updates from structural changes that require approval.
5. Ask targeted questions when a material decision is missing. When reconstructing `Análise` from implementation, label inferred requirements as hypotheses and ask for confirmation when they affect delivery meaning—existing code behavior does not prove business intent.

## 2. Preserve Approved Structure

The heading hierarchy reflects developer decisions and often the publication format. Never reorganize headings for editorial preference, and never simulate a main section using bold text or H3 to bypass approval.

- **Explicit approval required:** creating, deleting, moving, or changing the level of any **H1**, or **renaming or deleting any existing heading** (at any level). A generic prompt such as "improve the organization" is not approval for a specific structural change. If the exact change was already authorized, do not ask again. If a structural change arises after the plan, present the revision and wait for approval.
- **Allowed within an approved plan (no extra approval):** adding dated H2 entries (`Solicitação`/`Análise`), test-case H2s (`Testes`), or H3+/bold labels inside an existing section, provided they are coherent with the parent section.
- **Dated entries and collapsing:** append dated H2 entries by default for new pivots or sessions; minor same-session clarifications may amend the current entry in place. Whenever the developer explicitly asks to collapse dated entries, merge them cleanly into a single current entry without pushing back on the protected-heading rule.
- **New documents:** propose the Google Docs H1 skeleton from `references/padrao-tarefa.md` (`Título`, `Solicitação`, `Análise`, `Solução`, `Testes`, `Homologação`, `Produção`) and wait for explicit approval before writing.

Preserve the existing hierarchy of real documents as-is—including older documents that use H2 sections or a merged `Análise e Solução` section (keeping both responsibilities in the content). Do not force missing H1 sections onto another document.

For Google Docs exports, follow the exact formatting conventions in `references/padrao-tarefa.md` (bold headings, Markdown escapes, dated H2 entries instead of rewriting prior entries, `**Por**:` lines, `::` guide text, and `![][imageN]` references). Never normalize the Markdown.

## 3. Section and Evidence Rules

- **Solicitação:** preserve original meaning and authorship. Never add reconstructed requirements as if they were part of the original request.
- **Análise:** state confirmed needs, constraints, interfaces, and acceptance criteria (under `### **Critérios de Aceite**` inside the decision's dated H2). Explain the problem to solve—no investigation diary or retrospective justifications stated as facts.
- **Solução:** describe the final state, key decisions, behavior, and operational usage needed to understand the delivery. Connect the solution back to `Análise` needs; do not reduce it to a list of changed files.
- **Testes:** record only available evidence, distinguishing executed tests, static inspection, manual developer confirmation, and pending validation. Respect any explicit request to preserve this section. Summarize automated checks in a paragraph right after `# Testes`, and place manual visual/behavioral checks under `## Caso de Teste` headings (each `Caso de Teste` must include a screenshot placeholder `![alt][imageN]`). Follow the test-suite format, concrete `Esperado` values, and evidence/status precision rules in `references/padrao-tarefa.md`. Use the minimum cases needed to cover acceptance criteria; do not add regression cases by default (propose them in the plan). Never mark `Aprovado` by inference.
- **Homologação & Produção:** preserve existing content verbatim—including placeholders, notes, and `::` guide text—unless explicitly authorized to edit them. Never fill results by inference. In new documents, keep only the manual fields from the approved skeleton.
- **Images:** preserve existing `![][imageN]` references untouched. For new expected evidence, insert numbered descriptive placeholders per `references/padrao-tarefa.md`. A placeholder is not evidence (`Status` stays `Não executado`).
- **No agent chronology:** the task document holds the agreed plan and acceptance criteria in `Análise`, not agent work history. Keep checkpoints, discarded implementation attempts, and commit logs out of the delivery doc. Operational usage procedures may have steps; agent work history does not belong in the delivery doc.

## 4. Content, Readability, and Safety

- Verify claims against current sources before documenting contracts. On discrepancies, report the evidence and ask for the decision rather than silently choosing a business rule.
- Include prerequisites, configuration, usage modes, access, updates, effects, and limitations only when relevant to the delivery.
- For commands, state the repository/directory, preconditions, placeholders, and expected effect. Respect the indicated shell syntax and include platform variants only when required; never invent support.
- Never execute operational commands (deploys, migrations, integrations) merely to write examples.
- Repository-scoped documentation must be useful to someone who cloned only that repository; make external relations explicit by URL without assuming a parent workspace. For multi-repo tasks, identify the owner and context of each operation.
- Avoid internal repetition and keep the document self-contained: links complement the text but must not force the reader to open workspace files or chat to understand the solution. Use explicit URLs for external resources when available.
- **Zero internal workspace leakage:** the reader knows only the delivery repositories/projects. Never mention internal workspace files, planning artifacts, scratch scripts, or internal agent tools; reformulate by information origin as shown in `references/padrao-tarefa.md`.
- Never expose credentials or sensitive data in text, examples, or evidence.

## 5. Verify and Deliver

1. Compare the heading inventory and order before and after (ignoring `#` inside code blocks); confirm every protected structural change has explicit approval.
2. Confirm `Homologação`, `Produção`, other manual sections, and existing `![][imageN]` references are preserved verbatim.
3. Verify `Análise` distinguishes confirmed needs from inferences, `Solução` addresses `Análise`, no agent chronology or workspace-internal references leaked, and commands, paths, links, terms, and versions match current sources.
4. Differentiate documentary verification from functional execution: a passing build, copied artifact, or running process does not prove homologation.
5. Review the diff and run planned checks. Never add unverified success claims; disclose failures and unexecuted checks with their impact.
6. Summarize for the developer what was updated, which sources and checks back the content, and what decisions or evidence remain. Commit only per applicable authorization/policy, and never publish or modify Google Docs without explicit request and permission.
