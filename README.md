# Steam Library Health Auditor

**Find potential Steam library problems, reclaimable storage and better ways to organize your installed games — without automatically changing your game files.**

Free for personal and internal business use · Windows · Read-only audit · Work in progress

[![Download Steam Library Health Auditor](https://img.shields.io/badge/Download-Steam_Library_Health_Auditor-2ea44f?style=for-the-badge)](https://github.com/robbins123456-svg/steam-library-health-auditor-releases/releases)

**[Official downloads and release notes](https://github.com/robbins123456-svg/steam-library-health-auditor-releases/releases)** · [Quick start](#download-and-run) · [Screenshots](#screenshots) · [Privacy and support](Docs/PRIVACY.md)

## At a glance

Steam Library Health Auditor is a portable Windows utility that examines your Steam libraries and produces an interactive, local report. It is especially useful if you have multiple drives, frequently move or uninstall games, or want to understand where your storage is being used.

| What it can find | Why it matters |
|---|---|
| Potential duplicate game installations | Identify copies that deserve review before reclaiming space. |
| Leftover folders and untracked game files | Find possible storage recovery opportunities while protecting saves and mods. |
| Potentially recoverable installations | Investigate existing files before downloading games again. |
| Missing or inaccessible Steam libraries | Identify drives or library paths that need attention. |
| Installation and update concerns | Review Steam-reported missing/corrupt files or recent update failures. |
| SSD/HDD placement opportunities | Compare published game requirements with available drives. |
| Low free space and update-space concerns | Plan capacity for future Steam updates and game moves. |
| Changes between scans | Track findings, library health and progress over time. |

**You remain in control.** The audit never automatically deletes, moves, repairs or modifies Steam or game files. Findings and storage savings are advisory; confirm them in Steam and back up important files before acting. The health score measures library readiness, not physical drive health.

## Screenshots

### Interactive library health dashboard

![Steam Library Health Auditor RC3 dashboard with health score, storage estimates, and collapsible report sections](https://raw.githubusercontent.com/robbins123456-svg/steam-library-health-auditor-releases/main/Screenshots/02-dashboard.png)

*Actual RC3 report from a sample real-world audit. Potential cleanup estimates require verification; they are not guaranteed reclaimable space.*

<details>
<summary><strong>Actionable findings and duplicate installation review</strong></summary>

### Actionable findings

![Filterable findings with individual game evidence and recommendations](https://raw.githubusercontent.com/robbins123456-svg/steam-library-health-auditor-releases/main/Screenshots/03-actionable-findings.png)

### Potential duplicate cleanup

![Side-by-side retained and potentially redundant game installations with preservation guidance](https://raw.githubusercontent.com/robbins123456-svg/steam-library-health-auditor-releases/main/Screenshots/04-duplicate-cleanup.png)

</details>

<details>
<summary><strong>SSD/HDD placement and drive capacity</strong></summary>

### Game placement recommendations

![Game storage requirements and destination capacity checks](https://raw.githubusercontent.com/robbins123456-svg/steam-library-health-auditor-releases/main/Screenshots/05-storage-placement.png)

### Drive capacity and update-space reserves

![Library availability, storage media and free-space warnings](https://raw.githubusercontent.com/robbins123456-svg/steam-library-health-auditor-releases/main/Screenshots/06-drive-capacity.png)

</details>

<details>
<summary><strong>Startup menu and console audit</strong></summary>

### Startup menu

![RC3 startup menu showing audit, settings, updates and support options](https://raw.githubusercontent.com/robbins123456-svg/steam-library-health-auditor-releases/main/Screenshots/01-startup-menu.png)

### Console audit summary

![Read-only console scan results and recommended next actions](https://raw.githubusercontent.com/robbins123456-svg/steam-library-health-auditor-releases/main/Screenshots/07-console-audit-summary.png)

</details>

*Screenshots are from the actual application; selected identifying details have been obscured for public display. Your results will vary.*

## Download and run

1. Open the [official releases page](https://github.com/robbins123456-svg/steam-library-health-auditor-releases/releases).
2. Choose the newest appropriate release and download **SteamLibraryHealthAuditor.zip** under Assets. Download the matching SHA256SUMS.txt to verify the archive.
3. Extract the entire ZIP into a folder you can write to.
4. Open **Start Here.bat**, then press Enter or select **1 — Run library audit**.
5. Review the local interactive report when it opens.

No GitHub account is needed for the public download. Internet access is optional for the audit itself. Application updates are available from option 7 with explicit approval.

**v4.5.5-rc.5 — WORK IN PROGRESS / PRE-RELEASE.** The integrated engineering build passed 270 Windows PowerShell regression checks, including verified internal staging, activation, rollback, backup rotation and synthetic scans sharing the same report history. Final versioned package and interactive acceptance are separate checks. This is a pre-release; cloud-provider synchronization and interrupted updates may still require manual recovery. See the official releases page for published builds.

---

## Detailed documentation

## AI disclosure

This tool is developed with AI assistance. I set the goals and guide development; AI tools help draft and revise code, tests, analysis and documentation. Verification includes automated checks and hands-on use. The project’s test documentation and release notes describe the checks performed, known limitations and work still in progress.

## What it does

- Locates registered Steam libraries and flags inaccessible drives.
- Reports game-sized untracked folders, orphaned manifests, remnants, uncertain download staging, and other findings.
- Identifies possible duplicate installations, showing per-copy sizes, recent file-write evidence and source-library paths **without claiming which copy is active or safe to delete**.
- Classifies findings as **VERIFY**, **REVIEW**, **CLEANUP**, or **IGNORE**, with guidance rather than automatic changes.
- Tracks scan history and significant changes in a collapsible, reorderable local report with System, Light and Dark appearance.
- Offers read-only SSD/HDD storage-placement suggestions, separating researched requirements from unknown titles.
- Optionally checks public Steam Store storage requirements after explicit first-run consent; the preference persists and is limited to the first audit you launch in each calendar month.

## Privacy

The audit is local-first. Optional Steam requirements lookups and manual application updates are separate from local diagnostic export. The auditor does not automatically transmit audit or support data. See [Privacy and support reports](Docs/PRIVACY.md) for the full notice. Keep support reports local; private diagnostic intake is not yet open.

## Getting started

**Performance recommendation:** Pause Steam downloads, installations and updates before starting the audit, especially when a mechanical hard drive (HDD) is in use. Concurrent Steam disk activity can substantially increase scan time. Resume downloads after the audit finishes. The auditor does not pause or alter Steam itself.

Installed-folder size measurements can run concurrently across distinct mapped disks (up to four workers, one per disk). Ambiguous mappings and failed worker measurements fall back to sequential sizing. Use the active `Run_Audit.ps1` with `-SequentialScan` in PowerShell to disable parallel sizing for troubleshooting.

**Official distribution only:** Obtain `SteamLibraryHealthAuditor.zip` and its matching `SHA256SUMS.txt` from the [official GitHub Releases page](https://github.com/robbins123456-svg/steam-library-health-auditor-releases/releases) when the desired release is available. Do not obtain repackaged copies or third-party mirrors. The checksum detects mismatches; it is not an independent publisher signature.

1. Extract the ZIP to a folder of your choosing, for example `C:\Tools\Steam Library Health Auditor`.
2. Double-click **`Start Here.bat`** and press Enter or choose 1.
3. On first launch, answer the optional Steam requirements lookup prompt.
4. Open the generated `Reports\SteamLibraryAudit_Viewer.html` if it does not open automatically.

The audit does **not** delete, move, repair, verify, or rewrite Steam/game files. It creates or updates its own reports under `Reports` and preference/cache files under `Program/Working`, unless you choose a different report folder.

### Start Here menu

| Menu | Action |
|---|---|
| 1 (or Enter on initial menu entry) | Run library audit; on first audit, choose whether to enable monthly Steam requirements refresh. |
| 2 | Refresh game storage recommendations; requires an existing audit and separate approval. Run another audit afterward. |
| 3 | Open latest audit report. |
| 4 | Create a local support report (Basic, Detailed, Full or Customize). |
| 5 | Settings — monthly Steam requirements preference and previous-version backup restore/removal. |
| 6 | Help — open the quick-start README. |
| 7 | Check for auditor application updates — manual check, separate download and install approvals. |
| 8 | Contact Support — Gmail, Outlook.com/Hotmail, default mail application or copyable template. |
| 0 or Q | Exit. |

### Reading the report

- **Theme:** System follows the browser/Windows appearance preference; Light and Dark override it. Theme and section order are saved locally in the browser when permitted. Use the toolbar to change them; storage may not persist between browsers or file locations.
- **Recommended cleanup (verify first):** combines high-confidence CLEANUP findings with additional duplicate and orphan/residual recommendations. The per-library table uses the same total. Review and recoverable amounts can overlap it; do not add these amounts together. Health and history continue to use original finding metrics.
- **History details:** History scan rows expand to show every saved new, resolved and action-changed finding, including recorded paths, actions and sizes, and significant metric changes since the preceding retained snapshot. Resolved means the previous finding is absent from the current scan; an action change to IGNORE is tracked separately. A resolution is not proof of repair or deletion, and unavailable libraries or changed scan scope can affect comparisons.
- **Section highlights:** collapsed headers show relevant attention counts, cleanup estimates, history changes and discovery status. Counts describe the whole report, not the current table filters.
- **Storage Placement:** shows drive capacity warnings, current media evidence and per-game destination checks. Missing libraries pulse every two seconds unless reduced-motion settings disable animation.

### Storage and preservation details

Conditional duplicate guidance can recognize equal-sized unregistered copies when complete bounded inventories of relative paths, file lengths and file-write timestamps match a uniquely retained, registered installation. This is metadata equivalence only, not byte-for-byte content verification. A matching inventory must agree with the measured folder size. Inventories over 100,000 entries, unreadable paths and reparse points do not establish a match. Duplicate and orphan/residual guidance includes up to 12 relative save/mod/config path examples and a count of possible preservation items; these are name-based clues, not proof of personal data. Check external save locations and Steam userdata too. Confirm the retained installation in Steam and preserve unique data before removing anything.

Drive warnings remain visible when Storage Placement is collapsed. Critical free space means less than 5%; amber means below the recommended reserve; unavailable libraries are red with a continuous two-second yellow-to-red pulse (disabled by reduced-motion settings). The recommended free-space reserve is the larger of 15% of volume capacity and the largest observed planned update-staging size for a currently registered installation on that volume. The audit reads at most the last 30,000 lines of each local Steam content log (current and previous), pairs update starts with same-timestamp Fully Installed / Update Started states, and retains per-AppID maxima in Program/Working/update-stage-history.json. This is logical planned staging, not measured peak disk usage or a guarantee for future updates; sparse files and alternate staging locations can reduce local usage. Missing history stays unknown. Destination checks preserve the reserve after a move, including the incoming game's observed staging requirement, and remain advisory, per game, not a combined move plan. No game files are modified or hardware information sent online.

Drive media is identified from Windows storage metadata. If Windows leaves the medium unspecified, the auditor may use a local, attribute-only seek-penalty query on directly attached disks. The report identifies this inference and leaves unsupported or ambiguous devices Unknown; it does not request elevation or send hardware identifiers online. If the direct disk query is unavailable, the built-in Windows `fsutil fsinfo sectorinfo` volume query can supply seek evidence. On an interactive launch, if a uniquely identified supported disk remains Unknown, choose 1 (HDD), 2 (SSD), or 3/Enter (Unknown). Choices are saved locally under `Program/Working/DriveMedia` using a hashed hardware identity, not the drive letter, and only used when automatic detection is unavailable. Use `Program\Run_Audit.ps1 -ReviewDriveMedia` in PowerShell to revisit unresolved disk choices, or `-NoMediaPrompt` to suppress prompts for unattended runs. Unknown is not confirmed SSD or HDD: SSD-required/preferred games on it are flagged for review, and it is not a verified HDD destination. Localized or inaccessible seek-query output may require manual confirmation.

The duplicate/orphan recommendation totals are gross logical folder sizes, not guaranteed space recovered. Do not remove a folder merely because it matches an inventory. Verify the retained location in Steam first and back up personal files. Check Steam Downloads before removing stale staging data. USB link speed is not measured; an identified external SSD may still be bottlenecked by its connection.

### Refresh preferences

Use Start Here option 5 (Settings) to enable or disable monthly requirements checks without running an audit. On the first audit, Enter or y enables the optional lookup and n declines. Option 2 performs a separately approved manual refresh after an audit; rerun the audit to apply cached results. For an offline run, use the PowerShell example below. Direct scanner invocation is offline. The optional HTTPS requests send installed game AppIDs, not local paths or Steam credentials. No background lookup runs.

### Support and application updates

Option 4 creates a local Basic, Detailed, Full or customized support ZIP after preview and approval. Select the intended audit attempt; unavailable or overwritten linked evidence is not replaced with another audit. Custom starts with Basic defaults: toggle categories, B resets to Basic, D resets to Detailed, E edits the comment, P previews and returns to selections, C requests exact ZIP approval, and Q cancels. In the archive preview, Enter/N advances, E skips to the final page, and Q cancels. Skipping does not change the included contents or bypass explicit ZIP approval; changes invalidate the prior preview. The auditor keeps up to three exact private report snapshots (32 MiB each) under `Program/Working/SupportAttempts` for recent selected attempts. Unsafe or unverifiable files are not pruned automatically. Cloud synchronization may independently upload these local files. Keep ZIPs local in `Support Reports` unless the maintainer requests a private submission after intake opens; see [Privacy](Docs/PRIVACY.md).

Option 8 opens Contact Support with Gmail, Outlook.com/Hotmail, default mail handler or clipboard choices; review and send the generic email yourself. Webmail opens in your default browser; no automatic attachments, sending or uploads. Contact is also offered after ZIP creation. The maintainer sends a case-specific Dropbox File Request only if evidence is needed and intake is available. General support is available internationally; initial diagnostic file intake is planned for US users only and is not yet open.

Option 7 checks the official public GitHub release endpoint only after approval, with separate prerelease opt-in, download and installation approvals. Starting with RC5, verified updates are staged in internal version folders and activated at the existing installation location. Keep using the same Start Here.bat or desktop shortcut. Settings, reports, caches, logs and support ZIPs remain in place. Retaining a previous-version rollback backup is optional (default yes); Settings can restore or remove it. Older managed backups are retired after successful activation when safe. The initial package remains as a fixed bootstrap seed. After activation, the old menu exits and offers to open the new version; declining launch does not undo the update. No automatic audit, background checks or diagnostic uploads.

**Upgrading from RC3 or RC4:** those releases still contain the old side-by-side updater. On an ordinary local installation it can install RC5 in a new sibling folder and optionally copy its allowlisted settings, caches and latest audit history. Open the new RC5 Start Here.bat and update your shortcut once. Alternatively extract the official verified RC5 ZIP into a new ordinary local folder. If the older updater refuses a linked/OneDrive path, use this manual extraction route; do not bypass path validation. Keep the old installation until you have confirmed the new one and preserved any reports, support evidence and settings you need. The stable-path updater applies to subsequent updates from RC5 or newer. Locally available Cloud Files paths are checked conservatively; a normal non-synchronized writable folder is recommended when cloud paths are unavailable or locked.

### Run from PowerShell outside the program folder

After a stable-path update, resolve the active Program directory before invoking advanced scripts; the root Program directory is the bootstrap seed and may be an older version. Prefer Start Here.bat for ordinary use.

```powershell
$auditorRoot = 'C:\Tools\Steam Library Health Auditor'
& "$auditorRoot\Start Here.bat"

# Resolve the active payload in Windows PowerShell 5.1 (allow local script execution).
Import-Module "$auditorRoot\Program\Source\Modules\ApplicationUpdate.psm1" -ErrorAction Stop
$activeProgram = Get-AuditorActiveProgramDirectory -InstallationRoot $auditorRoot

# Completely offline, no browser launch, use a custom report folder:
powershell -NoProfile -ExecutionPolicy Bypass -File "$activeProgram\Run_Audit.ps1" -NoRecommendationRefresh -NoMediaPrompt -NoOpenReport -ExportDirectory "$auditorRoot\CustomReview"
```

## Requirements and output

Windows with **Windows PowerShell 5.1** (reference runtime) and a local Steam installation. No separate runtimes, cloud accounts, or internet connection are needed for the offline scanner.

| Generated file | Purpose |
|---|---|
| `Reports/SteamLibraryAudit_Latest.json` | Structured findings and history |
| `Reports/SteamLibraryAudit_Viewer.html` | Local interactive viewer |
| `Reports/SteamLibraryAudit_README.txt` | Instructions linked from the viewer |
| `Reports/SteamLibraryAudit_Latest.html` | Optional legacy report |
| `Reports/SteamLibraryAudit_Latest.csv` | Optional CSV export |
| `Reports/ScanLogs/` | Timestamped local diagnostic traces |
| `Program/Working/update-stage-history.json` | Historical logical update staging maxima |
| `Program/Working/DriveMedia/` | Local unresolved-drive choices, keyed by hashed hardware identity |
| `Program/Working/storage-placement.local.json` | Optional public requirements cache |
| `Program/Working/recommendation-refresh-state.json` | Monthly requirements lookup preference and attempt history |
| `Program/Working/SupportAttempts/` | Local audit-attempt evidence for support exports |
| `Support Reports/` | User-approved local support ZIPs |

The viewer has an overall health score, per-library details, consolidated repeated-game rows, filters, sortable findings, action steps, storage-placement suggestions, and historical events. The viewer does not need a web server. Legacy HTML and CSV retain the original finding metrics; the interactive viewer includes the combined recommendation layer. Reports and traces can contain local paths and game inventory. Inspect before sharing; do not distribute your Reports or Program/Working folders.

**Interpret results conservatively.** A file timestamp cannot prove which Steam copy launches; missing drives do not imply drive failure; an unknown SSD requirement is not a recommendation to use HDD; and files marked CLEANUP can still contain saves, mods or other personal content. The health score is a triage score, **not hardware SMART health**.

## License and permitted use

Copyright (c) 2026 robbins123456-svg.

Distributed under the included [Steam Library Health Auditor Freeware License (2026 Edition)](LICENSE), **not MIT or an open-source license**.

- Free to use for personal work or internal business operations.
- Paid hands-on consulting using the tool on a customer's computer is allowed without selling or providing the program itself.
- Private modifications and internal deployment are allowed.
- **No selling, external redistribution (including unchanged free copies), rebranding, or repackaging** without separate written permission. Direct others to the official distribution source for their own copy.

See the full packaged `LICENSE.txt` (repository `LICENSE`) for the authoritative terms. Repositories or copies previously lawfully released under other licenses may have separate permissions.

## Release status

**v4.5.5-rc.5 — pre-release / active development.** RC5 introduces stable-location application updates, optional managed rollback and conservative cloud-aware updater path checks. The integrated engineering build passed 270 Windows PowerShell regression checks, including verified internal staging, activation, rollback, backup rotation and synthetic scans sharing the same report history. Final versioned package and interactive acceptance are separate checks. This is a pre-release; cloud-provider synchronization and interrupted updates may still require manual recovery. The private development repository, local reports and validation materials are not part of the download.

For user-facing technical details see the `Documentation` folder in the ZIP (or `Docs` in the distribution repository).

### Download staging and overlapping advice

Aged download staging is not proof of abandonment. Nonzero or unmeasured staging requires REVIEW; use Steam Downloads to resume, cancel, retry, or verify. Measured zero-byte staging remains IGNORE. A recovery finding for an exact conditional duplicate with a registered retained installation is reconciled to REVIEW, not an instruction to reinstall a redundant copy.

### Steam update/integrity concerns

Steam update/integrity concerns are now VERIFY findings when recent recognized Steam content-log failure evidence can be attributed to a unique current staging path, or a uniquely registered local manifest marks files missing/corrupt. The auditor reads at most 30,000 lines each from current and previous local content logs; recognized errors from the past 30 days are superseded by a later retry or explicit clean completion. Manifest-only flags do not require a log. This is Steam-reported evidence, not independent file hashing or physical disk diagnosis. Logs and flags may be incomplete; absence of a finding does not establish integrity. Raw Steam logs are not exported. VERIFY update concerns are shown separately from recoverable installs; no removal is recommended.

### Unified health scoring

Health scoring method 2 measures operational readiness, not physical disk health. Overall and per-library scores use the same five deduction categories: unavailable/invalid libraries, installation/update integrity and recovery, unresolved tracking/review (size and count, not proof of waste), confirmed cleanup, and free-space/update reserve (8 points below reserve, 15 critical, up to 30 overall; shared volumes counted once). Minor review paths under 25 MiB have a bounded count contribution. IGNORE and unknown capacity/media are not faults. Exact duplicate paths and overlapping duplicate groups are deduplicated; conditional cleanup is not scored again as confirmed waste. The viewer exposes deductions; history preserves method 1 results without drawing a trend or claiming health change across the method boundary. Normal active staging is not yet reliably distinguishable from uncertain staging; REVIEW remains conservative.

### Steam-managed shared data

Exact unregistered Steam-managed shared folders (Steam Controller Configs, Steamworks Shared, _CommonRedist) are excluded from untracked-game findings and game-folder counts; a matching install manifest takes precedence. Similar names and broad prefixes are not excluded. Manifest quoted values now preserve escaped quotes, backslashes and Unicode, and top-level AppState fields do not accidentally match nested keys. This is not a full validation of malformed Steam metadata.
