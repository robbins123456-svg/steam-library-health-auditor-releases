# Soundtracks, storage evidence and missing recommendations

Updated 2026-09-21. The drive-health implementation described below is historical: removed in v4.5.4 at user request because the available status-only readings were not sufficiently diagnostic. Drive capacity/free space and media mapping remain; no reliability-counter queries or hardware-health display remain. Soundtrack support and recommendation refresh remain active.

## Soundtracks

Two live findings were false positives: standalone albums were present in the same library's `steamapps/music/<installdir>`, while the auditor checked only `steamapps/common/<installdir>`. A soundtrack name now triggers the music-folder fallback. This is a name-based hint, not an authoritative AppID type parser; localized/nonstandard names may still require review. Existing folders establish presence, not content integrity.

The viewer always offers soundtrack instructions, and soundtrack manifest rows use those instructions in both report formats. In Steam Library, enable Soundtracks in the dropdown below Home and select the album. Download Album installs the files. Use Verify integrity under Installed Files only if Steam exposes it for that album; browsing and playing a track tests accessibility, not full verification. Remove the local download through Manage/Uninstall if offered, not permanent account removal. Older soundtrack DLC uses the parent game's Properties/DLC checkbox and the parent game's verification flow. No Steam action is executed by the auditor.

Sources: [Steam soundtrack help](https://help.steampowered.com/en/faqs/view/4DBA-E6A9-1115-7852), [Steamworks soundtrack storage and DLC distinction](https://partner.steamgames.com/doc/store/application/soundtrackapp).

## Drive health (historical, removed in v4.5.4)

After volume/partition/disk mapping, query `Get-Disk` status and `Get-StorageReliabilityCounter -Disk` once per disk. Report provider status, operational status, temperature, wear percentage used, power-on hours and uncorrected read/write errors. Missing counters remain null; unavailable or access-denied telemetry never becomes a zero or Healthy. No elevation is attempted by the application. This snapshot is separate from scoring and placement eligibility; it does not promise that a disk will not fail. No benchmarks, repairs, SMART resets or surface tests run.

Sources: [Microsoft reliability cmdlet](https://learn.microsoft.com/en-us/powershell/module/storage/get-storagereliabilitycounter), [counter semantics](https://learn.microsoft.com/en-us/windows-hardware/drivers/storage/msft-storagereliabilitycounter).

## Obtaining advice

The package ships a sourced baseline and an optional Steam requirements refresh, distinct from the application updater (Start Here option 7). The direct scanner never accesses the network; the normal launcher can optionally refresh after consent. Choose Start Here option 2 after the first audit, then rerun the audit. By default, only installed games >=20 GiB are researched; `Program\Update-PlacementRules.ps1 -MinimumGB 0` in PowerShell includes all installed sizes, including skipped sizes. The threshold is configurable and never implies a storage recommendation.

The Steam requirements refresh reads the previous report, sends AppIDs to Steam's public appdetails endpoint, and caches a dated derived rule and source link locally. It extracts explicit SSD-required wording from minimum requirements and SSD recommendation/recommended-specification wording separately. It does not infer HDD Fine from silence. Failed requests retain prior cached entries and exit with code 2 after saving successful results. Unknown entries remain honest gaps. Missing reports stop with a clear instruction to scan first. Reviewed bundled rules take precedence; new releases maintain those reviewed rules, while the requirements refresh updates unbundled entries. Cached advice has a visible checked date and is not a live guarantee of current requirements.

The bundled database now contains twelve rules, with source URLs and checked dates. Nine additional SSD decisions were reviewed against publisher wording on Steam on 2026-09-21. No raw store pages, account data or local game inventory are bundled. More HDD Fine rules require affirmative evidence or documented testing rather than a size cutoff.

## Current release candidate

The scanner reports capacity and media, not hardware health. Windows storage metadata, local seek evidence and saved user choices can identify media; ambiguous devices remain Unknown. USB throughput is not measured. The normal launcher offers optional first-run consent for monthly public requirements checks, and a manual refresh remains available. Option 5 changes the persistent lookup preference without scanning; option 2 requires an existing audit and separate approval, then another audit to apply the results. Direct scanner runs are offline. Review dated rules before moving any installation; the auditor never performs the move.
