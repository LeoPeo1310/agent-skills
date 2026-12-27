---
name: verified-archive-filing
version: 1.0.0
description: File finished work, reports, scripts, media and documents into a 3-tier archive (24/7 primary archive, optional cloud copy for non-confidential files, optional local backup) without overwriting, verify every copy with SHA-256, log each filing, and clean up completed or large artifacts from the agent workspace only after 0-error verification. Use whenever an agent archives or files results. Includes a First-Run Setup that asks for your own paths once.
---

# Verified Archive Filing (1. Primary Archive, 2. Cloud Copy, 3. Local Backup)

A shared procedure for one or many agents to file finished work in an ordered, versioned and hash-verified way, and to keep the agent workspace clean afterwards.

## 1. First-Run Setup (Onboarding)

Before touching any file, check the configuration:

1. Look for `archive-config.md` next to this skill (or in the location your agent uses for skill settings). If it does not exist, use the **Configuration** block in section 6 of this file.
2. If any required value is still a `<PLACEHOLDER>`, or `archive-config.md` is missing and section 6 is unchanged, **STOP before any file operation** (no copy, move, upload, archive creation or deletion).
3. Ask the user once, in one message, for:
   1. **Primary 24/7 archive destination**: for example a Raspberry Pi, a NAS, or a local path that is always online. Also ask whether the user wants a separate filing log in each enabled archive tier (default: `_log/filing-log.md` inside each tier) or a single central log in the primary archive.
   2. **Optional cloud mirror**: which cloud storage, if any, and **which categories are confidential** and must never be uploaded to the cloud.
   3. **Optional secondary local backup**: for example a desktop PC, synced only when it is already online.
   4. **Workspace auto-cleanup preference**: whether completed or large artifacts may be removed from the agent workspace after a 0-error `sha256sum -c` verification, and which lightweight active files must stay local (for example indexes, notes, cards, active scripts, drafts in progress).
4. Save the answers once to `archive-config.md` (never write private paths into a copy of this skill that will be shared or published).
5. Confirm the saved configuration to the user in one short summary, then continue with the filing.

From the second run on, read the saved configuration and work without asking again. If a destination in the configuration is unreachable, do not guess a replacement: file to the reachable higher-priority destinations, note the missing one in the log, and catch it up later.

## 2. Mandatory Fresh-Load Rule

- Load this skill **fresh before every filing**. Do not file from memory or from an older copy in the conversation.
- This keeps one single source of truth: when a rule changes in this skill, every agent picks up the change on its next filing.
- Do not keep parallel filing skills with overlapping or older rules. Point specialist workflows to this skill instead.

## 3. 3-Tier Storage Priority

File in this order:

1. **Primary 24/7 archive (always first).** Always online, local, full data ownership. Holds everything, including confidential material.
2. **Optional cloud copy (second, non-confidential files only).**
   - Skip every file or category marked confidential.
   - Keep the original format: disable automatic conversion to cloud-native document formats, so files and SHA-256 hashes stay unchanged.
   - Check for duplicates before and after upload, because some cloud storages allow several files with the same name in one folder instead of versioning.
   - Before uploading, check whether the target folder is shared. Never put private or confidential data into a shared folder, and never change sharing settings without an explicit request.
3. **Optional local backup (third, when awake).** If the backup machine sleeps or is off, do not wake it just for a backup. Catch up when it is online anyway.

If no cloud copy or local backup is configured, file to the primary archive only.

## 4. Safety and Format Rules

These rules apply to every destination.

- **Never overwrite.** If a file with the same name but different content already exists, move the superseded version together with its old checksum file into `old-versions/` inside the same topic folder, then write the new version. Use no-clobber copies (`cp -n`, `Copy-Item` without `-Force`).
- **Skip identical duplicates.** If a file with the same name and an identical SHA-256 already exists at the destination, neither overwrite it nor move it to `old-versions/`. Skip it and report it as already present.
- **Never delete inside archives** without explicit human approval. This includes moving cloud files to trash.
- **No destructive mirror or purge syncs** (for example `robocopy /MIR`, `robocopy /PURGE`, `rsync --delete`).
- **Markdown first.** Store notes, reports and documentation as Markdown (`.md`) instead of PDF. Keep PDF only for documents that arrived from outside as PDF, signed or official documents, and files that were sent as PDF.
- **Do not archive clutter:** ZIP files (extract them first), caches, virtual environments, temporary logs and scratch folders. Archive third-party scripts, but never execute them.
- **File names:** keep names in UTF-8 NFC or ASCII so Linux, cloud and Windows stay consistent.
- **Literal paths:** on Windows PowerShell, quote paths with spaces and use `-LiteralPath` when names contain `[` or `]`.
- **Large transfers:** pack sources as POSIX/PAX tar archives with NFC file names, and split large transfers into checksummed chunks of at most 100 MiB. Record the SHA-256 of every chunk.
- **Deduplication (optional):** for transfers with many identical files, lossless content deduplication can shrink the transfer. Reconstruction must be bit-exact and verified by hash.

## 5. Verification, Logging and Auto-Cleanup

### 5.1 Prepare and hash

1. Check which files are confidential and must stay out of the cloud copy.
2. In the source folder, create `sha256sum` checksums for all files to be filed and save them as `SHA256SUMS_<name>_v<X>_<date>.txt` (UTF-8, relative paths).

### 5.2 File to each destination

1. Transfer the archive or files to a temporary folder on the target.
2. Verify the bundle hash (the SHA-256 of the transferred tar archive or chunk) before unpacking.
3. Apply the no-overwrite rule from section 4, then copy with no-clobber.
4. At the target, run `sha256sum -c SHA256SUMS_<name>_v<X>_<date>.txt` (or `Get-FileHash -Algorithm SHA256` against the checksum file on Windows PowerShell) and confirm `OK` for **every** file, with **0 errors**. Some cloud storages only expose size or MD5; there, check for duplicates and matching sizes, and keep the precomputed `SHA256SUMS` file as the binding record.
5. Append one entry to the filing log: date and time with time zone, agent name, destination, file count and checksum file name. Each enabled archive tier maintains its own `filing_log`; if only one log is configured (the primary tier's), record every tier's filing there. Append only, never rewrite the log, and never put confidential file names or paths into a cloud log.
6. Remove your own temporary transfer folders.

Two-stage verification means: the bundle hash proves the transfer arrived intact, and the per-file `sha256sum -c` proves every single file at the destination matches the source.

### 5.3 Workspace auto-cleanup (only if enabled in the configuration)

1. **Precondition:** the primary archive copy is verified with `sha256sum -c` and **0 errors** and logged. For non-confidential data, the configured cloud copy must be complete as well.
2. **Check for concurrent changes:** immediately before deleting anything from the workspace, re-scan the source folder and re-hash its files. Confirm that no file has changed or been removed and that no new file has been added since the files were hashed or packed (section 5.1). This matters especially when several agents work in the same workspace. If anything differs, do not delete: file and verify the current state again, or keep the files.
3. **Keep in the workspace:** lightweight active working knowledge such as indexes, cards, compact knowledge bases, active scripts, drafts in progress, and anything the agent needs for ongoing work.
4. **May be removed from the workspace:** completed or large archived source and result files and folders (for example PDF packages, media, old releases, finished repositories or exports) and your own temporary tar files.
5. **Record the location:** if the agent keeps a local index, note the primary archive location there so archived data can be found again.
6. If it is unclear whether a file is still needed, keep it or ask.

The automatic cleanup applies **only to the agent workspace**, never to the primary archive, the cloud copy or the local backup.

## 6. Configuration Template

Copy this block to `archive-config.md` during First-Run Setup and replace the placeholders. Leave optional destinations as `none` if they are not used.

```yaml
# archive-config.md
primary_archive:
  destination: <PRIMARY_ARCHIVE>          # e.g. Raspberry Pi / NAS / local path, online 24/7
  filing_log: <PRIMARY_ARCHIVE_LOG>       # default: _log/filing-log.md inside the primary archive

cloud_copy:
  destination: <CLOUD_COPY_OR_none>       # optional
  confidential_categories: <CONFIDENTIAL_CATEGORIES_OR_none>   # never uploaded to the cloud
  keep_original_format: true
  duplicate_check: true
  filing_log: <CLOUD_COPY_LOG_OR_none>    # e.g. _log/filing-log.md inside the cloud copy

local_backup:
  destination: <LOCAL_BACKUP_OR_none>     # optional, e.g. desktop PC
  sync_only_when_online: true             # never wake the machine just for a backup
  filing_log: <LOCAL_BACKUP_LOG_OR_none>  # e.g. _log/filing-log.md inside the local backup

workspace_cleanup:
  auto_cleanup_after_verified_filing: <yes_or_no>
  keep_local: <LIGHTWEIGHT_ACTIVE_FILES>  # e.g. indexes, cards, active scripts, drafts

rules:
  old_versions_folder: old-versions
  max_chunk_size_mib: 100
```

Each enabled archive tier maintains its own `filing_log`. If the user prefers a single central log, configure only `primary_archive.filing_log` and set the other tiers' `filing_log` to `none`: those tiers then fall back to the primary tier's log. A `filing_log` set to `none` is a valid choice, not a missing value. Never record confidential file names or paths in the cloud copy's log.

## Pitfalls

- **Cloud duplicates:** check the target folder before and after each upload.
- **Premature cleanup:** never remove workspace files before the primary archive copy passed `sha256sum -c` with 0 errors and was logged.
- **Archive deletion:** cleanup never applies to archives.
- **Unreachable backup:** skip it for now and catch up later; never wake a sleeping machine just for a backup.
- **Shared skill copies:** keep real paths only in `archive-config.md`, never in a version of this skill that you share.

## Changelog

- **1.0.0 (2026-12-27):** Initial public release — 3-tier priority, First-Run Setup onboarding, fresh-load rule, no-overwrite (`old-versions/`), two-stage SHA-256 verification (Linux/macOS + Windows PowerShell), concurrent-change check before workspace auto-cleanup, and per-tier filing logs.
