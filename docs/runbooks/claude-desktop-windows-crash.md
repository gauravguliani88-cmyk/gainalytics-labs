# Runbook: Claude Desktop (Windows) closes and "Repair" fails

**Last incident:** 2026-08-22 (third occurrence). Resolved by switching from the MSIX build to the classic installer build.

## Symptoms
- Claude Desktop suddenly won't open; Windows shows "Can't open the app… select Repair… reinstall or contact your administrator."
- Settings → Apps → Claude → Advanced options → **Repair** fails with "We couldn't repair this app. Try again in a bit."
- A fresh reinstall works for ~10 minutes, then the app dies again — typically right after it opens its **built-in browser pane**.

## Root cause (diagnosed 2026-08-22)
Known bug in the **MSIX (Store-packaged) build** of Claude Desktop:
a GPU-process crash in the in-app browser pane makes Windows flag the package
`Modified, NeedsRemediation`, after which Windows refuses to launch the app and
Repair/re-register usually cannot recover it. The machine itself was healthy
(`sfc /scannow` clean, DISM clean, only Windows Defender installed).

Tracked upstream:
- https://github.com/anthropics/claude-code/issues/80444 (GPU crash leaves MSIX unlaunchable until Repair)
- https://github.com/anthropics/claude-code/issues/84333 (package silently becomes Modified, NeedsRemediation)
- https://github.com/anthropics/claude-code/issues/83028 (reproducible on Intel integrated GPU during browser pane use)

Reinstalling the MSIX build only clears the flag; the next crash re-triggers it.

## Diagnosis commands (admin PowerShell)
```powershell
# Is the package flagged? Status other than "Ok" = this bug
Get-AppxPackage -AllUsers | Where-Object {$_.Name -match "Claude"} | Select-Object Name, Version, Status

# Deployment log — repair/update failures with error codes
Get-AppxLog | Select-Object -Last 40

# App activation (launch) failures
Get-WinEvent -LogName Microsoft-Windows-TWinUI/Operational -MaxEvents 30 |
  Where-Object {$_.Message -match 'Claude'} | Format-List TimeCreated, Message
```

## Permanent fix (applied 2026-08-22)
1. Remove the MSIX build completely (admin PowerShell):
   ```powershell
   Get-AppxPackage -AllUsers | Where-Object {$_.Name -match "Claude"} | Remove-AppxPackage -AllUsers
   ```
2. Install the classic installer (win32/Squirrel) build instead:
   ```powershell
   winget install Anthropic.Claude    # choose the non-msstore source if asked
   ```
3. If the app doesn't appear in the Start menu for the normal user account
   (winget ran elevated), run `Claude Setup.exe` once as the normal user —
   plain Open, NOT "Run as administrator". Then launch the **Claude** app entry,
   not the Setup exe.

Why this works: the installer build is a plain desktop app with no MSIX package
state, so Windows has no "NeedsRemediation" mechanism to lock it out. A crash
becomes "reopen the app," not "spend an hour repairing."

Chats are never lost by any of this — they live in the claude.ai account.

## Follow-ups after the fix
- Reboot once (clears stuck file locks under `C:\Program Files\WindowsApps\Deleted`).
- Update the graphics driver (the underlying crash is GPU-related, esp. Intel iGPU).
- Delete the leftover `Claude Setup.exe` download.
- If the app crashes even once on the installer build: collect logs from
  `%LOCALAPPDATA%\AnthropicClaude` and file/append to the GitHub issues above.

## Things that looked relevant but were NOT the cause
- `error 0x5` (access denied) entries in `Get-AppxLog` deleting files under
  `WindowsApps\Deleted` (WhatsApp/Paint/SurfaceHub leftovers) — cleanup noise,
  cleared by a reboot.
- Antivirus — only Windows Defender present.
- System file corruption — `sfc` and `DISM /RestoreHealth` both clean.
