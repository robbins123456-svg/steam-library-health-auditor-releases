# Design

## Purpose

Steam Library Health Auditor is a read-only Windows diagnostic tool for Steam library state. Its job is to detect, explain, prioritize, and report evidence. It does not perform maintenance actions on Steam or game files.

## Design principles

1. **Read-only first** — scanning and reporting may create audit output, but game/library data is never automatically changed.
2. **Evidence over guesses** — findings should be based on observable filesystem or Steam metadata state.
3. **Conservative actions** — ambiguous cases are REVIEW, not CLEANUP.
4. **PowerShell 5.1 compatibility** — the scanner must continue to run on Windows PowerShell 5.1.
5. **Scanner/viewer separation** — collection/classification logic stays in PowerShell; presentation stays in the HTML viewer.
6. **Generated output is disposable** — JSON/viewer/CSV output is not source code.
7. **User control** — remediation guidance explains what the user can do; the auditor does not take the action for them.

## Architecture

```text
Steam registry + libraryfolders.vdf + filesystem
                    |
                    v
          SteamLibraryAudit_v4_5_0.ps1
                    |
          +---------+----------+
          | modules + models   |
          | classification     |
          | scoring            |
          | history/events     |
          +---------+----------+
                    |
                    v
        SteamLibraryAudit_Latest.json
                    |
                    v
  SteamLibraryAudit_Viewer.template.html
                    |
                    v
       SteamLibraryAudit_Viewer.html
```

Legacy single-file HTML and CSV output remain optional compatibility paths.

## Module responsibilities

- `Utilities.psm1` — shared formatting, path normalization, module loading, folder size helpers
- `SteamScanner.psm1` — Steam detection, library discovery, manifest parsing, filesystem evidence collection
- `Core.psm1` — finding and library-health record construction
- `Classification.psm1` — finding materialization, action/reason classification, Impact scoring, name resolution
- `Scoring.psm1` — metrics, per-library scores, overall health score
- `Guidance.psm1` — human-readable remediation guidance
- `History.psm1` — previous-history loading and snapshot helpers
- `FindingEvents.psm1` — deterministic normalized multiset event comparison
- `StoragePlacement.psm1` — disk mapping, preservation safeguards, offline placement and destination checks
- `JsonExport.psm1` — JSON schema serialization and viewer generation
- `Html.psm1` / `Reporting.psm1` — console and legacy HTML reporting support

## Finding model

A finding represents one observed condition and includes, where applicable:
- library
- category
- status
- confidence
- AppID/name
- size/evidence counts
- action
- reason
- recommendation
- path
- Impact

Actions are:
- `VERIFY`
- `REVIEW`
- `CLEANUP`
- `IGNORE`

`CLEANUP` is advisory only. The application never removes the referenced path.

## Health scoring

Overall and per-library health are triage scores, not disk-health measurements. Scores may consider counts, availability, classification, and data magnitude. A scoring change is a product-policy change and should be regression-tested separately from refactoring.

## History and events

Each output location may retain up to 30 snapshots in JSON history.

The current event system compares the prior finding set with the current finding set and can identify:
- new findings
- resolved findings
- findings whose action changed

Event identity/transition rules should remain deterministic and should be tested before future expansion.

## Viewer contract

The tracked source template is `Program/Source/SteamLibraryAudit_Viewer.template.html` in the extracted package (`Source/SteamLibraryAudit_Viewer.template.html` in development).

The generated `SteamLibraryAudit_Viewer.html`:
- embeds the scan JSON
- is self-contained/offline
- supports sorting and filtering
- renders remediation guidance
- shows history and finding events

Viewer changes must not alter scanner classification or scoring behavior unless explicitly scoped to do so.

## Compatibility and safety constraints

- Windows PowerShell 5.1 behavior matters, especially module import scope and path-provider behavior.
- Do not provider-resolve unavailable drive letters before availability checks.
- Preserve UTF-8 handling for Steam metadata.
- Do not make network access a requirement for scanning or reporting.
- Do not treat an unavailable Steam library as proof of corruption or disk failure.

## Future maintenance modes

Any future assisted-maintenance or Doctor Mode capability must be isolated from the auditor's default behavior. It must be opt-in and must preview every proposed change before explicit user confirmation.

## v4.5.1 policies

Reports default to Reports in an extracted package and Working/Latest in development. Placement recommendations are advisory and do not penalize a game merely for its storage medium; method 2 separately scores capacity reserve. Preservation review runs after cross-library reconciliation and reason assignment, before metrics. Method 2 separates confirmed cleanup from bounded unresolved-review size and count penalties, avoiding double counting. See STABILIZATION_POLICY.md for the scoring policy.

## Current release candidate

The scanner collects bounded per-run folder evidence, parallelizes installed sizing by mapped disk, and uses local update logs for planned staging reserves. Duplicate inventory matches are metadata-only. Original finding/score metrics remain separate from additional verification-required cleanup advice. The viewer aggregates both recommendation types by library, supports System/Light/Dark appearance and browser-local preferences, and remains self-contained. No USB negotiated-speed or hardware-health measurement is included.

Collapsed section highlights summarize existing findings and advisory totals without affecting classifications, scores, filters or history. Missing-library flags animate on a two-second cycle unless reduced motion is requested.
