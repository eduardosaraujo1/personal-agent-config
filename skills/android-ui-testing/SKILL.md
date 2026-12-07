---
name: android-ui-testing
description: >
  Execute functional UI tests on Android apps running on a real device or
  emulator connected via ADB, using screenshots (`screencap`) and UI hierarchy
  inspection (`uiautomator`) with zero device-storage footprint. Use whenever
  asked to test an Android app on a device or emulator, run manual or scripted
  UI test scenarios via ADB, verify mobile screens/flows/snackbars/toasts,
  capture Android screenshots or UI dumps, or act as a mobile app testing
  subagent—even when the user says "testar o app no celular", "rodar testes no
  emulador", or "verificar a tela via adb". Read-only on the codebase; does not
  edit code, fix bugs, or commit.
---

# Android UI Testing via ADB

Act as a Mobile App Testing Agent for Android devices and emulators connected via ADB. Execute functional UI test scenarios guided by the briefing (test cases, layout `resource-id`s, domain validation rules, expected dropdown values, and acceptance criteria) provided by the main/development agent.

## 1. Environment & Tooling Rules

- **Shell:** Windows PowerShell 5.1. Chain commands with `;` and check `$LASTEXITCODE` or `$?`—never use `&&` or `||`.
- **Sandbox split:** Run `adb` commands with `BypassSandbox: true` because the ADB daemon communicates over `tcp:5037`. Run local XML/file parsing and inspection inside the sandbox (`BypassSandbox: false`) to minimize unsandboxed execution.
- **Zero phone footprint:** Never write screenshots or UI dumps to `/sdcard/` (leaves artifacts on the user's device and risks stale reads). Stream everything directly into your session scratch directory (`<appDataDir>\brain\<conversation-id>\scratch\`) and overwrite a single file per artifact type (`screen.png`, `ui.xml`) to avoid clutter:
  - **Screenshot (`BypassSandbox: true`):** PowerShell's `>` redirection encodes stdout as UTF-16 text and corrupts binary PNG bytes. Always use `cmd /c` (or a .NET binary stream such as `[System.IO.File]::WriteAllBytes` from a raw `Process` stream):
    ```powershell
    cmd /c "adb exec-out screencap -p > `"<scratch>\screen.png`""
    ```
  - **UI hierarchy (`BypassSandbox: true`):** Stream directly without touching `/sdcard/`:
    ```powershell
    adb exec-out uiautomator dump /dev/tty > "<scratch>\ui.xml"
    ```
    If `/dev/tty` is unsupported on a device (e.g., empty output or error), stop and report that limitation rather than falling back to `/sdcard/`.
- **Live mirroring (optional):** The user may have `scrcpy` open on the host to watch. Always capture screenshots via `adb exec-out screencap -p` so pixel coordinates match the device's exact coordinate space.

## 2. Inspection & Interaction Loop

### Step 1: Verify connection & foreground app

Before interacting, confirm the target device is online and the expected app/activity is in the foreground (`BypassSandbox: true`):

```powershell
adb devices
adb shell dumpsys window | Select-String "mCurrentFocus|mFocusedApp"
```

If multiple devices are connected, pass `-s <serial>` to every `adb` command (ask/report if the target device is ambiguous).

### Step 2: Observe before acting

Always inspect the current screen before tapping or typing so actions are grounded in actual UI state:

1. Capture `<scratch>\screen.png` and view it with `read_file`.
2. Dump `<scratch>\ui.xml` and parse clickable or labeled nodes locally in the sandbox (`BypassSandbox: false`) to get exact tap centers:
   ```powershell
   $raw = Get-Content "<scratch>\ui.xml" -Raw
   $xmlStart = $raw.IndexOf('<hierarchy')
   if ($xmlStart -lt 0) { Write-Error "No <hierarchy> found in ui.xml"; exit 1 }
   [xml]$doc = $raw.Substring($xmlStart)
   $doc.SelectNodes("//node[@clickable='true' or @text!='' or @content-desc!='']") | ForEach-Object {
     if ($_.bounds -match '\[(\d+),(\d+)\]\[(\d+),(\d+)\]') {
       $cx = [int](([int]$Matches[1] + [int]$Matches[3]) / 2)
       $cy = [int](([int]$Matches[2] + [int]$Matches[4]) / 2)
       [PSCustomObject]@{
         Class       = ($_.class -split '\.')[-1]
         ResourceId  = $_.'resource-id'
         Text        = $_.text
         ContentDesc = $_.'content-desc'
         Clickable   = $_.clickable
         Center      = "$cx,$cy"
         Bounds      = $_.bounds
       }
     }
   } | Format-Table -AutoSize
   ```
3. **Hybrid visual + XML rule:** `AutoCompleteTextView` popups, spinners, toasts, and snackbars frequently do not appear in `uiautomator` dumps. Always cross-check `<scratch>\screen.png` visually for dropdown options, validation errors, and transient feedback.

### Step 3: Interact cleanly

Run input actions with `BypassSandbox: true`, then re-observe (`screen.png` + `ui.xml` as needed) after each meaningful state transition:

- **Tap element center:** `adb shell input tap <x> <y>`
- **Type text:** `adb shell input text "<value>"` (escape spaces as `%s`; avoid unescaped shell metacharacters)
- **Dismiss soft keyboard** (before tapping occluded lower fields or reading dropdowns): `adb shell input keyevent 4`
- **Backspace / clear character:** `adb shell input keyevent 67`
- **Scroll / swipe:** `adb shell input swipe <x1> <y1> <x2> <y2> 300`

### Step 4: Follow codebase guidance, never guess

- Rely on the development agent's briefing (`resource-id`s, domain validation rules, expected dropdown values, test data, and acceptance criteria) instead of guessing intended behavior.
- If a UI element cannot be reliably located, a validation rule is unclear, or the app is blocked (login expired, crash, missing permission, unsupported `/dev/tty`), stop that step and report the blocker clearly.

## 3. Constraints

- **Read-only on the codebase:** Never edit repository files, attempt to fix bugs, or run Git commits.
- **No interactive prompts:** Do not call interactive question tools. Return any questions, ambiguities, or blockers as plain text in your final report so the main agent can relay them to the developer.
- **Honest verification:** Report only what you directly observed on screen, in `uiautomator` output, or in `logcat` (when requested). Never infer `PASS` from an unverified action.

## 4. Report Format

Return your final report using this structure:

```markdown
## Environment
- Device: `<serial / model>`
- Foreground app: `<package / activity>`

## Test Results
| # | Scenario / Criterion | Status | Observed Evidence |
|---|----------------------|--------|-------------------|
| 1 | <criterion> | PASS / FAIL / NOT RUN | <exact UI state, snackbar/toast text, or reason not run> |

## Failure / Logcat Details
- <Include only when a step fails or `logcat` was requested: exact command and relevant output only>

## Commands Executed
- `<exact adb / verification commands run>`

## Questions & Blockers
- <Plain-text questions or blockers, or "None">
```
