# Finding Semantics

Steam Library Health Auditor reports evidence; it does not perform cleanup or repair.

## Actions

### VERIFY
Use Steam's own Install/Verify flow against the same library when existing game data appears recoverable but Steam does not currently recognize it.

VERIFY does not guarantee a zero-download recovery. Steam may still download missing or updated files.

### REVIEW
Evidence is mixed, incomplete, or potentially user-specific. Inspect the path before changing anything.

Large REVIEW items should not be treated as confirmed waste merely because of size.

### CLEANUP
The auditor has relatively strong evidence that data is residual or stale.

CLEANUP is advisory only. Before manually removing anything, check for saves, mods, screenshots, configuration, or other personal/custom files.

### IGNORE
The finding is low-value or normally expected enough that routine cleanup is not recommended.

## Common categories

### Recovery / large untracked
Game-like data exists without matching active install metadata. Prefer Steam Install/Verify into the same library before considering deletion.

### Residual / tiny residual
Leftover data from a game that is no longer installed there. Small residuals are often harmless.

### Installed elsewhere / duplicate
These are related but distinct cases. **Installed elsewhere** means an untracked folder name matches a manifest install-folder name in another registered Steam library; it does **not** prove which installation Steam actually launches, or that either folder is stale. This cross-library reconciliation is always **REVIEW** (not CLEANUP), including when an earlier generic residual classification was CLEANUP. **Duplicate** means the same AppID appears in multiple manifests and likewise needs review rather than an automatic active-copy claim.

Use Steam > Settings > Storage to identify the installation Steam currently manages. Inspect both locations for unique saves, mods, screenshots, profiles, and configuration files before changing anything. Manifest presence and modification times are evidence, not definitive active-install proof.

### Download
Partial or potentially stale Steam download data. The audit cannot reliably distinguish active, queued, paused or abandoned staging from age alone. Age by itself does not establish that Steam has abandoned a download. An old download whose size could not be measured is **REVIEW**, not CLEANUP; the path may be inaccessible or actively managed, and unknown bytes are not counted as confirmed cleanup space. The underlying folder-size reader represents enumeration failures as `-1` and skipped measurements as `null`; both are treated as unknown and exported as `null` for download findings. A download staging entry measured at **0 bytes** is **IGNORE** regardless of age: there is no measurable storage to reclaim, and Steam may reuse it. Neither an empty entry nor unknown bytes should prompt manual deletion. All download staging with a measured **positive** size or unknown size requires REVIEW regardless of age, unless attributable recent integrity/update-failure evidence requires VERIFY. Check Steam Downloads and prefer Steam's resume, cancel, retry or verify controls; age alone never justifies CLEANUP.

### Shader cache / Workshop
These can be normal Steam leftovers. Their presence alone is not evidence of corruption and usually does not require preventive action.

### Library
A registered Steam library is unavailable or structurally invalid. An unavailable path can mean a disconnected/removable drive or a changed drive letter; it does not automatically mean disk failure or Steam corruption.

## Confidence

Confidence is evidence strength, not the probability that deletion is safe.

## Impact

Impact is a prioritization score based on the current finding model. It helps order attention; it does not override Action or Confidence.

## Health score

Overall and per-library health are triage scores. They are not hardware-health/SMART measurements.

## History events

The current event system can record:
- `new` — a finding appeared since the prior run
- `resolved` — a prior finding is no longer present
- `changed` — the finding remains but its Action changed

Event history is descriptive; it does not imply the auditor changed the filesystem.

## Preservation guard (v4.5.1)

After classification and cross-library reconciliation, save/profile/config/mod/plugin/screenshot/cloud-state indicators in residual or untracked folders force REVIEW. Size alone cannot override this. The indicator count includes matching directories and filenames as well as known save/config extensions. It is conservative evidence, not proof that all user state was found.

## Recommended cleanup (verify first)

The interactive viewer combines original high-confidence CLEANUP findings with separate duplicate and orphan/residual recommendations, including per-library totals. These are gross estimates, not guaranteed savings. Original REVIEW/VERIFY findings can overlap; do not sum the categories. KEEP means proposed retained copy, not proof of active launch location. An equal-size duplicate requires a matching complete bounded relative-path, length and timestamp inventory for the equivalent-copy recommendation; no content hashes are compared. Preservation examples are relative name-based clues, not an exhaustive backup list. Confirm the retained installation in Steam and preserve unique data, including external saves and Steam userdata. History, scoring, console and legacy exports retain original metrics.
