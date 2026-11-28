# Storage Placement Advisor

Status: implemented in the v4.5.5-rc.3 pre-release; the original implementation order below is historical.

## Goal

Add a read-only storage-placement analysis layer to Steam Library Health Auditor. The feature should help users decide which installed games are worth keeping on SSD/NVMe and which are reasonable candidates to move to HDD through Steam.

The auditor remains advisory only. It must not move games, rename folders, delete data, or alter Steam metadata.

## Core scope

Collect and report, where Windows exposes the data:
- Steam library path and drive letter
- physical disk number and model
- bus type and media type
- total, used, and free capacity
- installed game AppID, name, current library, and size

Classify storage guidance separately from health findings:
- `SSD Required`
- `SSD Preferred`
- `HDD Fine`
- `Unknown / Review`

Placement advice must not reduce a library's health score simply because a game is on one medium or another.

## Recommendation evidence

Prefer a small local AppID rules database with confidence and rationale. The direct scanner and local reporting remain offline; Start Here offers separate optional Steam lookups. Optional consent-based network enrichment inspects published system requirements, but inferred recommendations should remain lower-confidence until validated.

For SSD/NVMe libraries, calculate current free space and total size of high-confidence HDD-suitable games so the viewer can show potential SSD capacity recovery.

## Preservation-aware residuals

A small stale folder without a game executable is not automatically disposable. Existing destination folders and installed-elsewhere residuals should be checked for likely user-state evidence, including:
- paths containing `save`, `savedata`, or `profile`
- `steam_autocloud.vdf`
- launcher user-state files
- configuration files/directories
- mod/plugin directories
- screenshots or other user-created content

If preservation-sensitive evidence exists, prefer `REVIEW` language or a future dedicated `PRESERVE` presentation state instead of routine `IGNORE` or `CLEANUP` guidance.

## Destination collision analysis

Before recommending a Steam move to another library, report whether the expected destination install folder already exists and summarize:
- destination folder size
- executable or Steam API evidence
- likely save/profile/config/mod evidence
- manifest presence for the same AppID

This should make Steam move failures easier to diagnose without encouraging deletion of folders that contain saves.

## Viewer scope

Add a dedicated Storage Placement section with:
- per-drive media type and free space
- SSD pressure summary
- high-confidence HDD candidates ranked by recoverable space
- keep-on-SSD titles
- ambiguous/review titles
- destination-library free-space context
- destination-collision warnings

The viewer should make clear that the user performs any move through Steam.

## Original implementation order (historical)

1. Add regression fixtures for disk mapping, save-only residuals, and destination collisions.
2. Add physical-disk/library mapping to scanner output.
3. Add preservation-sensitive evidence detection.
4. Define a versioned AppID placement-rules format.
5. Add placement evaluation and recoverable-capacity calculations.
6. Extend JSON schema.
7. Add the Storage Placement viewer section.
8. Validate against mixed SSD/HDD fixtures and a representative live machine.

## Done criteria

The feature is ready when disk/library mapping is reliable or explicitly unknown, save-only and mod-only stale folders are never presented as obviously disposable, known SSD-required/preferred games are distinguished from HDD-suitable games, potential SSD recovery is computed without penalizing the storage medium (method 2 separately scores capacity reserve), destination collisions are surfaced before a recommended move, and all behavior remains read-only and Windows PowerShell 5.1 compatible.

## Implemented mapping and rule contract

Get-Volume by file path -> associated partitions -> one backing Get-Disk. Media uses a unique physical identity match (UniqueId, or matching serial/model/capacity), Windows media type, supported local seek-penalty queries, and locally saved user choices for unresolved disks. Bus/model alone is insufficient. Unknown remains distinct from HDD and SSD. JSON `storagePlacement` contains libraries, games, per-game destinations, potentialSsdBytes, readyCandidateBytes and rulesVersion. Library capacity is per volume, not additive across libraries sharing it.

Rules schema version 1 uses appId, category, confidence (0..100), rationale and source URL; reviewed date is recorded at database level. High confidence means >=85. Ready candidates require an SSD source, HDD Fine, fully installed StateFlags=4, known size, a distinct known HDD volume, sufficient free space for size plus the provisional 1 GiB check and the post-move reserve, an existing steamapps directory, and no destination folder/AppID collision. Candidate totals do not reserve shared destination capacity.

The three initial rules cite publisher/Steam requirements retrieved 2026-09-21. Requirements are dated evidence; update rules deliberately. Unresearched games remain unknown.

## Adaptive capacity and connection limitations

Recommended reserve is max(15% of volume capacity, largest applicable historical logical update staging plan). Current and previous Steam content logs are read locally with a 30,000-line limit per file; same-time Fully Installed/Update Started evidence excludes initial installations. Historical maxima persist locally. Sparse files, alternate staging and future patches mean this is not actual peak consumption or a guaranteed requirement. Unknown history does not establish zero need. Destination reserves include the incoming game's known staging plan; recommendations are per game, not a simultaneous move plan. Critical means below 5% free; amber means below reserve; unavailable libraries are separately flagged. Media type is distinct from connection speed; USB negotiated-speed assessment is not implemented.
