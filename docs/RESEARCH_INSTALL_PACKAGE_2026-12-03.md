# Research: an install and uninstall package for the Battle Dice demo (2026-12-03)

## 1. Conclusion first

- **Recommended:** a **per-user Inno Setup installer** (`BattleDice-Setup-<version>-x64.exe`) wrapped
  around the PyInstaller one-folder build that CI already makes and smoke-tests.
  - No administrator rights, no UAC prompt. Installs to `%LOCALAPPDATA%\Programs\BattleDice`.
  - Uninstall from **Settings > Apps** like any other program, or silently from a command line.
  - Silent switches work for Intune (Win32 app) and winget later, with no change to the package.
  - Inno Setup 6.7.1 is **already installed** on the GitHub `windows-2025` and `windows-2022` runner
    images, so CI needs no new download.
- **Effort:** one script of about 50 lines (`packaging/battle_dice.iss`) and two CI steps
  (compile; install, smoke test, reinstall, uninstall, check that nothing is left). One pull request.
- **Kept as is:** the zip artifact (portable, nothing installed) and the source launcher
  (`Play-BattleDice.cmd`).
- **Not recommended now:** MSI (WiX), MSIX outside the Store, PyInstaller one-file. Reasons in section 5.
- **Signing is a separate decision.** Unsigned, the installer gets the same SmartScreen warning the
  `.exe` gets today ("More info", then "Run anyway"). Options and costs in section 6.

## 2. What exists today (read from the repository)

| Piece | Where | State |
|-------|-------|-------|
| Standalone build | `packaging/battle_dice.spec` (PyInstaller, one-folder, windowed) | Built and smoke-tested on every Windows CI run |
| Artifact | `BattleDice-windows-x64` (zip of `dist/BattleDice/`) | Download needs a GitHub sign-in; unzip and run |
| Source launcher | `Play-BattleDice.cmd` → `scripts/Start-BattleDice.ps1` | Needs Python 3.15; builds `.venv` on first run |
| Player data (packaged build) | `%LOCALAPPDATA%\BattleDice\` (`logs`, `saves`, `settings.json`) | Written by the game, never inside the install folder |
| Repository | `jhardy82/DungeonDiceAdventure` | Public (matters for winget, section 7) |

The game already writes nothing next to its own files, so it can live in a read-only or per-user
program folder without any code change. That is the main reason every option below is cheap.

## 3. Options compared

| Option | Admin needed | Uninstall | Builds on CI runner today | Licence / cost | Player data on uninstall | Authoring effort |
|--------|--------------|-----------|---------------------------|----------------|--------------------------|------------------|
| **Inno Setup, per-user EXE** | No | Settings > Apps; `unins000.exe /VERYSILENT` | Yes (6.7.1 preinstalled) | Free; commercial users are asked to buy a licence | Kept unless we choose to remove it | Low: one script |
| WiX MSI | Per-machine: yes. Per-user MSI: possible but awkward | Settings > Apps; `msiexec /x` | Only WiX 3.14 (old line) preinstalled; v6 via .NET tool | v6 falls under the Open Source Maintenance Fee for revenue-generating use; v7 enforces EULA acceptance | Kept | Medium to high: hundreds of PyInstaller files need harvesting into components |
| MSIX, sideloaded | Unsigned: Windows 11 + admin + special publisher OID. Self-signed: certificate import (admin) | Clean, by Windows | Yes (Windows SDK `makeappx`) | Free | **Deleted**: new files the game makes under `AppData` are redirected into the package container and removed on uninstall | Medium; first-run friction is high for a demo |
| MSIX via Microsoft Store | No | Clean, by Windows | Yes | Free developer account; Microsoft re-signs, so no SmartScreen warning | **Deleted** (as above) unless flexible virtualization is declared | Medium + listing, age rating, certification (days) |
| Zip + PowerShell install script | No | Our own script | Yes | Free | Our choice | Low, but we own every edge case (shortcuts, uninstall entry, upgrades) |
| PyInstaller one-file EXE | No | Delete the file | Yes | Free | Kept | Lowest, but no Start menu entry or uninstall, slower start (extracts on every run), more antivirus false positives |

## 4. The recommended package in detail

### 4.1 Installer script (`packaging/battle_dice.iss`)

| Setting | Value | Why |
|---------|-------|-----|
| `AppId` | One fixed GUID, never changed | Upgrades and uninstall find the same program |
| `AppVersion` | Passed from CI (`/DAppVersion=` from `pyproject.toml`) | One source of truth for the version |
| `PrivilegesRequired` | `lowest` | Per-user install, no UAC |
| `PrivilegesRequiredOverridesAllowed` | `commandline` | `/ALLUSERS` still possible for a per-machine Intune deployment |
| `DefaultDirName` | `{autopf}\BattleDice` | Resolves to `%LOCALAPPDATA%\Programs\BattleDice` per-user, `Program Files` per-machine |
| `ArchitecturesAllowed` / `ArchitecturesInstallIn64BitMode` | `x64compatible` | The build is x64 |
| `CloseApplications` | `yes` | Restart Manager closes a running game before files are replaced; no game code needed |
| `[InstallDelete]` | `{app}\_internal` | An upgrade never leaves stale library files from an older PyInstaller build |
| `[Icons]` | Start menu entry; desktop shortcut as an unticked option | Normal, expected behaviour |
| `[Run]` | "Start Battle Dice" checkbox on the last page (`postinstall nowait skipifsilent`) | Silent installs never start the game |
| `SetupLogging` | `yes` | A log in `%TEMP%` for any support question |

### 4.2 Player data on uninstall (needs an owner decision)

- `%LOCALAPPDATA%\BattleDice\` holds saved heroes, settings and run logs. It is **outside** the
  install folder, so the uninstaller leaves it by default.
- Inno Setup's author advises not deleting per-user data on uninstall; it is the player's data.
- Three choices: **keep** (default, simplest), **ask** in an interactive uninstall ("Also delete
  saved heroes, settings and logs?", default No; a silent uninstall always keeps), or **always delete**.

### 4.3 CI proof (the package is tested, not only built)

All on the Windows runner, after the existing standalone smoke tests:

1. Compile: `iscc packaging\battle_dice.iss /DAppVersion=<version>`.
2. Silent install: `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /CURRENTUSER /LOG=<file>`; exit code 0;
   `BattleDice.exe`, the Start menu entry and the uninstall key under
   `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\{AppId}_is1` exist.
3. Run the **installed** `BattleDice.exe --smoke-test --smoke-out <file>`; expect `SMOKE TEST OK` and `frozen=True`.
4. Install again over itself (the upgrade path): exit code 0, smoke test still passes.
5. Silent uninstall: `unins000.exe /VERYSILENT /SUPPRESSMSGBOXES`. The uninstaller copies itself to
   `%TEMP%` and returns early, so the step waits until the install folder is gone (with a time limit)
   instead of trusting the first exit. <UNKNOWN> whether `Start-Process -Wait` alone is enough; the
   wait loop makes the test independent of that.
6. Check: install folder, Start menu entry and uninstall key are gone; `%LOCALAPPDATA%\BattleDice\`
   is still there (if "keep" is chosen).
7. Upload `BattleDice-Setup-<version>-x64.exe` as a second artifact beside the zip.

## 5. Why not the others, now

- **WiX MSI:** best for Microsoft-native enterprise tooling, but the PyInstaller output is hundreds
  of files that need harvesting into components, per-user MSI is awkward, and the runner only has the
  old WiX 3.14. The v6 licence (Open Source Maintenance Fee) is fine for a non-revenue demo but adds a
  question for later. Intune deploys the Inno EXE as a Win32 app just as well (section 7).
- **MSIX outside the Store:** an unsigned package needs Windows 11, an administrator PowerShell and a
  special publisher value; a self-signed one needs a certificate imported into Trusted People. Both
  are worse first-run experiences than an unsigned EXE. MSIX would also delete saved heroes on
  uninstall, because the game creates them under `AppData`.
- **MSIX in the Store:** the only route with no SmartScreen warning at no cost, but it needs listing
  work and certification, and the same save-data behaviour. Worth revisiting for a public release, not
  for an owner playtest.
- **One-file EXE:** no Start menu entry, no uninstall entry, slower start, more antivirus false positives.

## 6. Signing and SmartScreen

| Option | Cost | Who can use it | Effect |
|--------|------|----------------|--------|
| No signature (today) | Free | Anyone | SmartScreen warning on first run; some managed machines block it |
| Azure Artifact Signing (formerly Trusted Signing) | About $9.99/month | Organizations: USA, Canada, EU, UK. **Individuals: USA and Canada only**, with ID validation | Signed; warnings still appear until reputation builds (weeks, many clean installs) |
| OV certificate from a CA | About $150–300/year | Worldwide | Same SmartScreen behaviour as Artifact Signing; key must be on hardware or cloud HSM |
| Microsoft Store (MSIX) | Free | Worldwide | Microsoft re-signs; no SmartScreen warning |

For a demo that the owner plays, **unsigned is acceptable**. Artifact Signing integrates with GitHub
Actions (`azure/trusted-signing-action`) if signing is wanted later; Inno Setup can sign both the
installer and the uninstaller with the same command.

## 7. Later distribution channels (no change to the package)

- **Intune, Win32 app:** wrap with `IntuneWinAppUtil.exe`.
  - Install: `BattleDice-Setup-<version>-x64.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /CURRENTUSER`, install behaviour **User**.
  - Uninstall: `"%LOCALAPPDATA%\Programs\BattleDice\unins000.exe" /VERYSILENT /SUPPRESSMSGBOXES`.
  - Detection: registry, `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\{AppId}_is1`, value `DisplayVersion`.
  - Per-machine alternative: `/ALLUSERS` with install behaviour System, detection under `HKLM`.
  - <UNKNOWN>: not tried in a tenant; the command lines follow the documented Inno switches.
- **winget:** needs a public HTTPS download (a GitHub Release, possible because the repository is
  public) and a manifest with `InstallerType: inno` and `Scope: user`. Optional.
- **GitHub Releases:** would also remove the "sign in to GitHub to download the artifact" step.

## 8. Decisions for the owner

1. Build the per-user Inno Setup installer now (recommended), or another option from section 3.
2. Player data on uninstall: keep (recommended), ask, or always delete.
3. Signing: none for now (recommended), Artifact Signing, or OV certificate.
4. Publish installers as GitHub Releases, or keep them as CI artifacts only.

## 9. Confidence

| Criterion | Score (1–5) | Note |
|-----------|-------------|------|
| Clarity of reasoning | 5 | Each rejection has a stated cause |
| Evidence | 4 | Runner tool list, Microsoft Learn and Inno Setup docs read today; Intune and uninstaller-wait details not run |
| Completeness | 4 | Windows only; Android already installs and uninstalls as an APK |
| Compliance with standards | 5 | Per-user, no admin, documented silent switches, data kept by default |

Overall about 90%: the open points are the two `<UNKNOWN>` items above, both closed by the CI step in 4.3
or a tenant test.

## Sources

- GitHub runner images, installed software: [Windows 2025](https://github.com/actions/runner-images/blob/main/images/windows/Windows2025-Readme.md), [Windows 2022](https://github.com/actions/runner-images/blob/main/images/windows/Windows2022-Readme.md)
- Inno Setup: [overview and licence note](https://jrsoftware.org/isinfo.php), [Setup command-line parameters](https://jrsoftware.org/ishelp/topic_setupcmdline.htm), [PrivilegesRequired](https://documentation.help/Inno-Setup/topic_setup_privilegesrequired.htm), [author's advice on per-user data](https://groups.google.com/g/innosetup/c/0OimKiKkXoM)
- WiX: [Open Source Maintenance Fee](https://docs.firegiant.com/wix/osmf/), [WiX v6.0.0 announcement](https://www.firegiant.com/blog/2025/4/7/wix-v600-available/)
- MSIX: [unsigned packages](https://learn.microsoft.com/en-us/windows/msix/package/unsigned-package), [how packaged desktop apps run (AppData redirection, uninstall)](https://learn.microsoft.com/windows/msix/desktop/desktop-to-uwp-behind-the-scenes), [flexible virtualization](https://learn.microsoft.com/windows/msix/desktop/flexible-virtualization)
- Signing: [code signing options for Windows app developers](https://learn.microsoft.com/windows/apps/package-and-deploy/code-signing-options), [Artifact Signing quickstart (eligibility)](https://learn.microsoft.com/azure/artifact-signing/quickstart)
- Store: [free registration for individual developers](https://learn.microsoft.com/windows/apps/publish/whats-new-individual-developer), [Store FAQ (re-signing)](https://learn.microsoft.com/windows/apps/publish/get-started)
- winget scope: [winget-cli pull request 4167](https://github.com/microsoft/winget-cli/pull/4167), [Microsoft Q&A on user vs system scope](https://learn.microsoft.com/en-us/answers/questions/5936525/winget-user-vs-system-scopes)
