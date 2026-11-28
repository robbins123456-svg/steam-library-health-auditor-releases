# Filter counts and Steam installation discovery - 2026-09-21

## Filter behavior

Both Actionable Findings and All Findings / Evidence now recompute counts when either filter changes. Each library count reflects the selected action; each action count reflects the selected library. Selecting CLEANUP therefore shows cleanup counts, not each library's total findings. Zero counts remain selectable and show an explicit zero-row result; filters never silently reset. All restores the relevant facet. The two report sections retain independent selections. Sorting does not affect counts.

Rows store raw library/action keys separately from their display labels, so clearer wording does not break matching. A visible result summary reports shown and total rows. Full library paths remain visible and available in filter tooltips.

## Home versus library

Steam installation home is the client folder selected for the audit, using the existing auto-detection or explicit SteamPath override. It can also host a game library. Other game library folders are labeled Game library, with drive and folder; they do not need a separate Steam client. Two distinct library paths on one drive remain distinct. The selected home is not assumed to be the currently running client.

## Bounded discovery

The read-only check examines the selected home, registered libraries, registry installation entries, readable running Steam process paths, and common Steam folders at mounted drive roots, Games, and Program Files locations. `-SteamInstallSearchPaths` adds exact custom candidate directories. It does not recursively crawl disks or load other clients' libraries. This keeps normal startup bounded and avoids mislabeling every steamapps folder as another Steam installation.

A candidate requires a steam.exe file. Presence of config and steamapps is additional evidence, not proof the client is active, functional or unwanted. An executable-only copy is explicitly described as possibly incomplete or copied. No client is launched, selected, merged, uninstalled or removed. Candidate discovery does not change library or hardware health scores. Paths are normalized and deduplicated. Other custom installations can remain undiscovered.

## Current viewer behavior

Repeated game findings are grouped by compatible identity while retaining original per-library paths and actions. Filter counts use the original findings, not additional cleanup advice or registered-copy context. Section order and appearance preferences are browser-local when supported. No client is launched or changed by the auditor.
