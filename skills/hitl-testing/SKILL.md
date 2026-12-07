---
name: hitl-testing
description: >
  Split verification between fast automated/CLI/text-based checks run by the
  agent and concise manual UI test instructions executed by the developer
  (human-in-the-loop). Use whenever verifying or testing an app with a GUI
  (mobile/Android/iOS, web, or desktop), when acceptance criteria include visual
  or interactive behavior (screens, flows, forms, dropdowns, snackbars, toasts,
  animations, navigation), or when asked to test a UI feature—including in
  Portuguese ("testar o app", "testar na tela", "verificar o fluxo", "validar a
  interface", "rodar os testes"). Prefer this over slow screenshot-and-click
  GUI-driving loops unless the user explicitly asks for automated UI driving.
---

# Human-in-the-Loop Testing (HITL)

Divide testing along natural speed and reliability boundaries:

- **Agent owns code, CLI, and text-based verification:** builds, type-checks, linters, unit/integration/contract tests, API/CLI probes, database/state checks, and log inspection. These are fast, deterministic, and cheap to run.
- **Human owns interactive GUI verification:** tapping, typing, scrolling, checking layout/alignment, verifying dropdowns, toasts, snackbars, animations, and real-device or browser behavior. A human completes in seconds what a screenshot→think→tap agent loop takes minutes to do.

Do **not** fall into a slow screenshot/click/tap automation loop unless the developer explicitly asks you to drive the UI automatically.

---

## Workflow

### 1. Run automated & CLI checks first

Before asking the developer to touch the UI, run every relevant non-GUI check you can:

- Build / compile / bundle
- Type-check and lint
- Unit, integration, and API/CLI tests covering the changed logic
- Headless or text-based probes (e.g., `curl`, CLI invocations, `logcat` / server logs, fixture checks) when applicable

**Why:** Never ask the developer to manually test a broken build or a logic bug that an automated check would catch in seconds. If an automated check fails, report the failure and resolve it before handing off UI checks.

### 2. Map criteria to Automated vs. Manual UI

Split the task's acceptance criteria cleanly:

- **Automated (verified by agent):** criteria fully proven by tests, builds, or CLI output.
- **Manual UI (verified by developer):** visual, interactive, device-specific, or end-to-end GUI criteria.

Only put genuine GUI checks on the human's list—never ask the developer to manually verify things you already proved (or could prove) via code or CLI.

### 3. Reduce friction before handing off

When helpful and within your approved scope, prepare what the developer needs to start immediately:

- Exact command to launch/install the app or start the local server (if not already running)
- Specific test data, mock credentials, feature flags, or deep links/URLs needed for each scenario
- Any log-tailing command (e.g., `adb logcat`, browser console filter, server log) useful if a step fails

### 4. Hand off a concise Manual UI Test Checklist

Present the automated results first, then give the developer a short, scannable checklist they can run top-to-bottom without guessing.

Use this structure:

```markdown
## Automated Checks (Completed)
- `<command>` — PASS / FAIL (<brief note>)

## Manual UI Checks (Your Turn)

**Setup / Preconditions**
- <App build/URL/branch, test account or seed data, starting screen>

**Scenarios**
1. **<Scenario name>** *(covers AC#)*
   - **Do:** <exact, minimal user actions>
   - **Expect:** <specific observable UI result: text, state, toast/snackbar, navigation>
2. **<Edge / negative case>** *(covers AC#)*
   - **Do:** <exact invalid input or edge action>
   - **Expect:** <validation message, disabled button, error state>

**What to report back**
- Reply with `PASS` / `FAIL` per scenario (e.g., `1 PASS, 2 FAIL`).
- For any failure, share what you saw (and any error text, screenshot, or log snippet if relevant).
```

Keep each scenario tight: concrete actions and unambiguous expected outcomes, no filler prose.

### 5. Reconcile results honestly

- **Never mark a manual UI criterion as `PASS` before the developer confirms it.** Until then, record it as `PENDING HUMAN VERIFICATION` (or `NOT RUN`).
- Once the developer reports back, update the verification summary with their exact outcomes.
- If a manual UI check fails, treat the developer's observation as evidence, inspect the relevant code/logs, propose a targeted fix, re-run automated checks, and ask the developer to re-test only the affected scenario(s).

---

## Subagent Compatibility

If you are running as a subagent (unable to interact directly with the developer):

- Complete Steps 1–4 and return the **Automated Checks** summary and **Manual UI Checks** checklist as plain text in your report so the main agent can relay it verbatim to the developer.
- Do not call interactive question tools, edit code, or commit.
