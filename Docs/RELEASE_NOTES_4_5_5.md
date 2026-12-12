# Steam Library Health Auditor v4.5.5-rc.5 — Work in Progress / Pre-Release

**Status: in-progress release candidate, not a stable 1.0 product.** The application is evolving and findings must be independently reviewed before manual cleanup.

## About Steam Library Health Auditor

A free, portable Windows utility for inspecting Steam libraries, identifying potential duplicate installations and leftover files, checking library availability and update concerns, and reviewing SSD/HDD placement and storage capacity. It produces a local interactive report and never automatically changes Steam or game files. Results are advisory; confirm findings and preserve important files before acting.

[Official downloads](https://github.com/robbins123456-svg/steam-library-health-auditor-releases/releases) — download the ZIP under Assets, extract it, then launch `Start Here.bat`.

## RC5 changes

- Verified updates from RC5 onward activate internally at the existing location. The original Start Here.bat and desktop shortcut remain valid.
- A verified candidate menu readiness check precedes activation. Interrupted staging can be retried if its contents exactly match the approved archive. Concurrent packaged audit/refresh/support operations prevent activation.
- Reports, settings, caches, logs and support evidence remain in their original shared locations. Choose whether to retain the outgoing version for rollback (default yes); Settings supports restore and removal. One managed rollback generation is retained after successful cleanup, plus the fixed initial bootstrap seed. Unsafe, changed or unexpected files stop cleanup.
- Choose whether to start the new version after activation. The previous menu exits either way.
- Updater path checks now distinguish available Windows Cloud Files objects from unsupported links and unavailable placeholders. Cloud sync is not a guarantee of atomic remote updates; use an ordinary local folder if a provider blocks the operation.
- No changes to Steam ownership classification or health-scoring logic.

**Upgrading from RC3 or RC4:** those releases still contain the old side-by-side updater. On an ordinary local installation it can install RC5 in a new sibling folder and optionally copy its allowlisted settings, caches and latest audit history. Open the new RC5 Start Here.bat and update your shortcut once. Alternatively extract the official verified RC5 ZIP into a new ordinary local folder. If the older updater refuses a linked/OneDrive path, use this manual extraction route; do not bypass path validation. Keep the old installation until you have confirmed the new one and preserved any reports, support evidence and settings you need. The stable-path updater applies to subsequent updates from RC5 or newer. Locally available Cloud Files paths are checked conservatively; a normal non-synchronized writable folder is recommended when cloud paths are unavailable or locked.

## RC4 changes retained

- Support export works with locally available Windows Cloud Files objects, including tested OneDrive paths. Unsupported links, ambiguous paths and unavailable cloud objects are refused. Cloud synchronization may independently upload local reports; use a non-synchronized folder for private storage.
- The initial menu accepts Enter to start an audit; after returning to the menu, select 1 explicitly. A competing normal audit launcher in the same installation is refused rather than queued.
- Archive preview supports Enter/N to advance, E to skip to the final page, and Q to cancel. Skipping does not alter ZIP contents or bypass separate approval. Full export warns when requested evidence is unavailable and asks before proceeding with a partial ZIP.
- Recent audit attempts can retain up to three exact local report snapshots (32 MiB each). The selected report must match its original SHA256 and attempt marker. Older or unverifiable evidence is never replaced with another audit's data. Unsafe retention candidates stop rotation; historical reports already overwritten in prior releases cannot be reconstructed.
- Placeholder game names use a valid manifest title when available, an unambiguous same-AppID manifest title, a cached Steam Store title obtained during existing approved refresh, or an explicitly labelled install-folder fallback. No extra requests are required. Display names do not determine cleanup eligibility.
- Identifiable Steam download state and depot filenames can display an associated game title when local staging evidence agrees. Unknown associations remain unknown. This does not change finding actions, AppIDs, storage estimates or health scoring.
- Preservation guidance distinguishes broad save-like evidence from targeted path examples. Health deduction explanations distinguish manifest concerns from update failures without changing scoring arithmetic.

## Features retained from previous candidates

- Read-only Steam library health scan with duplicate-installation evidence, per-copy sizes, and latest observed file-write timestamps. These are never proof of deletion safety.
- A cleaner viewer: fixed README and overall scores, collapsed report sections, reorder by drag or up/down, browser-local saved order where supported, reset controls, and History runs displayed newest first without modifying saved history.
- Games with multiple findings (such as Forts across Steam libraries) now display as a single Conan-style table row, listing each original library path, action, size, confidence, and reason. This viewer-only presentation does not alter finding records or establish which copy is active.
- Recommendation-first Storage Placement layout, with actionable SSD/HDD guidance before a collapsible drive-status table.
- Action Legend located with Actionable Findings.
- The normal-user launcher offers one-time consent for public Steam Store requirements. If enabled, it refreshes on the first audit and first run in each later calendar month, never as a background job.
- Portable README link beside the generated HTML report, with commands that use the extracted package folder rather than the current PowerShell working directory.

- Expandable History rows: History scan rows expand to show every saved new, resolved and action-changed finding, including recorded paths, actions and sizes, and significant metric changes since the preceding retained snapshot. Resolved means the previous finding is absent from the current scan; an action change to IGNORE is tracked separately. A resolution is not proof of repair or deletion, and unavailable libraries or changed scan scope can affect comparisons.
- Attention highlights on collapsed section headers: action counts, cleanup estimates, library health, recent changes, history and installation discovery.
- System/Light/Dark viewer appearance with browser-local preference and reduced-motion support.
- Bounded parallel sizing across mapped disks, local media detection and saved unresolved-drive choices.
- Recommended cleanup combines high-confidence findings and verification-required duplicate/orphan advice in overview and per-library totals. Original health and history metrics stay separate; recovery/review can overlap these totals.

## Startup menu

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

Custom support reports use B/D for presets, E for comments, P for iterative exact preview, C for separate creation approval, and Q to exit. Contact Support is also offered after export. No automatic email sending, attachments or uploads. The updater requires separate consent to check, download and install; prereleases are opt-in. From RC5 it preserves the installation location and local data; optional application rollback is managed in Settings.

## Network and privacy

The ordinary audit reads Steam library paths and writes its own reports and local preferences/cache under Reports and Program/Working in the extracted package (or reports to a custom output location). It does not delete, move, repair, or rewrite Steam/game files. Optional online refresh queries Steam's public Store API using only AppIDs for installed games 20 GiB or larger. No passwords, account IDs, or local file paths are sent. User preference and recommendation results remain under Program/Working.

To skip online refresh for one run, resolve the active Program directory with `Get-AuditorActiveProgramDirectory` from the original ApplicationUpdate module and run its `Run_Audit.ps1 -NoRecommendationRefresh` in Windows PowerShell. Use Start Here option 5 to change the persistent preference and option 2 for a separately approved manual refresh. Direct scanner invocation remains offline.

The extracted package has one Start Here.bat, README.txt, LICENSE.txt, Program and Documentation; Reports and Support Reports are created as needed. Support ZIPs are local, optional and previewed before approval. Private diagnostic intake is not available yet. See [Privacy](PRIVACY.md). Manual application-update access is enabled for the pinned public GitHub endpoint, subject to explicit approval; The official endpoint lists published releases. Previous candidates added browser-based Contact Support with a copyable fallback, and iterative Custom support previews that return to selections before separate ZIP approval. No diagnostics are attached or transmitted.

Viewer theme and section ordering are stored by the browser when local file storage is permitted. It may not persist across browsers, file locations, or configurations that block file-page storage.

## Drive capacity guidance

Drive warnings remain visible when Storage Placement is collapsed. Critical free space means less than 5%; amber means below the recommended reserve; unavailable libraries are red with a continuous two-second yellow-to-red pulse (disabled by reduced-motion settings). The recommended free-space reserve is the larger of 15% of volume capacity and the largest observed planned update-staging size for a currently registered installation on that volume. The audit reads at most the last 30,000 lines of each local Steam content log (current and previous), pairs update starts with same-timestamp Fully Installed / Update Started states, and retains per-AppID maxima in Program/Working/update-stage-history.json. This is logical planned staging, not measured peak disk usage or a guarantee for future updates; sparse files and alternate staging locations can reduce local usage. Missing history stays unknown. Destination checks preserve the reserve after a move, including the incoming game's observed staging requirement, and remain advisory, per game, not a combined move plan. No game files are modified or hardware information sent online.

Conditional duplicate guidance can recognize equal-sized unregistered copies when complete bounded inventories of relative paths, file lengths and file-write timestamps match a uniquely retained, registered installation. This is metadata equivalence only, not byte-for-byte content verification. A matching inventory must agree with the measured folder size. Inventories over 100,000 entries, unreadable paths and reparse points do not establish a match. Duplicate and orphan/residual guidance includes up to 12 relative save/mod/config path examples and a count of possible preservation items; these are name-based clues, not proof of personal data. Check external save locations and Steam userdata too. Confirm the retained installation in Steam and preserve unique data before removing anything.

## Limitations

- Snapshot rotation can stop if an old snapshot is an unavailable cloud object, link or otherwise unverifiable. The latest report can still be used when its provenance verifies. Cloud compatibility is not a guarantee for all sync clients. Use an ordinary user-owned local directory; do not run elevated or in a directory writable by untrusted processes.
- The audit launcher lock is per installation; do not run separate installations against the same custom output directory concurrently. Other game launchers are not yet supported as ownership evidence.

- For best scan performance, pause Steam downloads, installations and updates, particularly on HDDs. Concurrent disk activity can significantly lengthen scans. The auditor does not change Steam's download state.

- The most recent file write could be from a game update, a mod, or preserved copy metadata; it cannot identify the copy Steam launches.
- Unavailable libraries do not necessarily indicate failed drives. Unknown file sizes are not counted as reclaimable space.
- No files are deleted and no Steam moves occur automatically. Storage placement is advisory, per-game, and preservation-aware.
- Online refresh can take time, fail due to connectivity, and perform a second scan to apply new cached guidance.

## License and distribution

Copyright (c) 2026 robbins123456-svg. The package is distributed under the included **Freeware License (2026 Edition)**, not MIT. Free personal/internal-business use and paid hands-on consulting are permitted; sale and external redistribution, including unmodified free copies, are not. Refer to the included `LICENSE.txt` for full terms.

The **development repository stays private**. Obtain the audited ZIP and matching checksum only from the [official distribution releases](https://github.com/robbins123456-svg/steam-library-health-auditor-releases/releases) when available. Development history, internal validation materials and local diagnostic data are not distributed.

## Acceptance status

The integrated engineering build passed 270 Windows PowerShell regression checks, including verified internal staging, activation, rollback, backup rotation and synthetic scans sharing the same report history. Final versioned package and interactive acceptance are separate checks. This is a pre-release; cloud-provider synchronization and interrupted updates may still require manual recovery.

USB connection speed assessment, broader launcher support and assisted maintenance are outside this candidate's scope. The scanner does not benchmark drives or provide SMART diagnostics.

- Independent-PC remediation corrections: age-only download staging cleanup removed; registered-keeper duplicate evidence reconciles overlapping recovery recommendations. Explicit update failure detection and method 2 health scoring are implemented, as described below.

- Steam update/integrity concerns are now VERIFY findings when recent recognized Steam content-log failure evidence can be attributed to a unique current staging path, or a uniquely registered local manifest marks files missing/corrupt. The auditor reads at most 30,000 lines each from current and previous local content logs; recognized errors from the past 30 days are superseded by a later retry or explicit clean completion. Manifest-only flags do not require a log. This is Steam-reported evidence, not independent file hashing or physical disk diagnosis. Logs and flags may be incomplete; absence of a finding does not establish integrity. Raw Steam logs are not exported. VERIFY update concerns are shown separately from recoverable installs; no removal is recommended.

- Health scoring method 2 measures operational readiness, not physical disk health. Overall and per-library scores use the same five deduction categories: unavailable/invalid libraries, installation/update integrity and recovery, unresolved tracking/review (size and count, not proof of waste), confirmed cleanup, and free-space/update reserve (8 points below reserve, 15 critical, up to 30 overall; shared volumes counted once). Minor review paths under 25 MiB have a bounded count contribution. IGNORE and unknown capacity/media are not faults. Exact duplicate paths and overlapping duplicate groups are deduplicated; conditional cleanup is not scored again as confirmed waste. The viewer exposes deductions; history preserves method 1 results without drawing a trend or claiming health change across the method boundary. Normal active staging is not yet reliably distinguishable from uncertain staging; REVIEW remains conservative.

- Exact unregistered Steam-managed shared folders (Steam Controller Configs, Steamworks Shared, _CommonRedist) are excluded from untracked-game findings and game-folder counts; a matching install manifest takes precedence. Similar names and broad prefixes are not excluded. Manifest quoted values now preserve escaped quotes, backslashes and Unicode, and top-level AppState fields do not accidentally match nested keys. This is not a full validation of malformed Steam metadata.

- Steam Input Configs (Workshop AppID 241100) is excluded from orphaned Workshop findings, because it holds Steam-managed controller layouts and does not require a local game manifest. For a single directly mapped ATA/SATA/NVMe/SAS disk, automatic media detection can now query its exact disk number or volume seek behavior even when Get-PhysicalDisk cannot match its identifiers. Conflicting physical matches, unsupported media, ambiguous backing disks and unsuccessful probes remain Unknown; no automatic media inference from bus type alone. A user-confirmed choice still requires stable disk identity.
