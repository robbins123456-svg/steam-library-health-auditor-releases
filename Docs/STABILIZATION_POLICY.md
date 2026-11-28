# Stabilization policy - 2026-09-21

For development only (tests are not included in the user ZIP), run `powershell -NoProfile -ExecutionPolicy Bypass -File Tests/Run-Tests.ps1` with Pester 3.4 or newer installed. Tests create synthetic Steam trees in Pester TestDrive and require no real Steam installation. Windows PowerShell 5.1 is the reference runtime.

Normal packaged runs generate JSON and the viewer in `Reports`; development runs retain `Working/Latest`. Explicit `-ExportDirectory` selects an independent report/history location. `-GenerateHtml` adds the legacy report; `-ExportCsv` works independently. `Source` contains only the template and code.

In the development repository only, run `powershell -NoProfile -ExecutionPolicy Bypass -File Build-Release.ps1` to create the curated `Releases/SteamLibraryHealthAuditor.zip`. Entries are sorted with fixed timestamps; identical source produces identical archives. Tests build twice, compare hashes, extract without Git, then run the packaged scanner twice and check history.

## Event identity

Identity is a JSON tuple of normalized library paths, normalized finding paths, category, and AppID. Multi-path lists are sorted/deduplicated. Category keeps different findings on one path separate; reclassification is intentionally resolved + new. Pathless findings use library/category/AppID. Names and sizes are display details, not identity. Identical keys are multisets: cancel matching action occurrences, then deterministically pair remaining actions. Nothing is silently overwritten. REVIEW/IGNORE transitions produce changed events. Newly added/removed IGNORE-only occurrences stay quiet. Ordering is new, resolved, changed, then library/path/category/name/action. An unchanged repeat has zero events. First valid report is a baseline; a previous valid empty report can produce new events.

## Historical scoring decision (method 1)

Reviewed three candidate byte penalties: cleanup + review (old), cleanup + 25% review, cleanup only (selected). REVIEW bytes are uncertain and may be user-created data; no fraction is evidence of waste. The bounded existing REVIEW count penalty remains, while cleanup byte thresholds and health bands remain unchanged. Placement advice never enters the health score.

Examples with two REVIEW findings, no stale libraries or large-untracked findings:

| Cleanup | Review | Old score | 25% candidate | Selected |
|---|---|---|---|---|
| 0 | 100 GiB | 84 | 92 | 99 |
| 10 GiB | 0 | 95 | 95 | 95 |
| 10 GiB | 100 GiB | 84 | 92 | 95 |

These examples are policy fixtures, not measurements of this machine. CLEANUP remains an advisory classification, not proof that deletion is safe. Preservation checks can downgrade findings to REVIEW before scoring. History across this policy change can show a score increase without filesystem changes; version 4.5.1 identifies the change.

The combined recommended-cleanup total is a separate viewer advisory metric; it does not enter these historical scoring formulas or original finding metrics. Current method 2 supersedes method 1: see RELEASE_NOTES_4_5_5.md for the five deduction categories, capacity reserve and bounded unresolved review penalties. History retains the method boundary. Fresh-package validation must be repeated for each candidate. Development tests, history and local evidence are deliberately excluded from the download.
