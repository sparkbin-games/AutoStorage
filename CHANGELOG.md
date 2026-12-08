# Changelog

## 1.1.2 — 9 December 2026

### Safe Delete
- New Safe Delete tool, available immediately after Storage Analyser and from the Home screen.
- Choose individual files and folders, review the size and item count, then decide how to delete.
- **Back up to Safe Vault first** or **Skip Safe Vault** and use the Windows Recycle Bin.
- Safe Vault is optional. No permanent-delete option was added.
- If a backup fails, is incomplete or cannot be verified, the originals are never deleted. You can retry, skip the vault and use the Recycle Bin, or cancel.

### Safe Vault
- Independent backup vault, completely separate from the Recycle Bin.
- Preserves folder structure, nested folders, hidden files, timestamps and attributes where Windows allows.
- Every backup is verified with SHA-256.
- Files that change, are locked or cannot be read cause the backup to stop safely.
- Restore whole backups or individual files and folders to original locations or another folder.
- Restore never silently overwrites existing files.
- Backups are compressed with Brotli when compression actually saves space.
- Vault usage shows the real disk space used, plus file, folder and backup counts.

### Safe Vault settings
- Choose the vault folder.
- Set a storage limit in GB, or 0 for unlimited.
- View current usage, file/folder counts and backup count.
- Set backup retention in days, or 0 to keep backups until manually removed.
- The app never deletes old backups to make room for new ones.

### Backups list
- Safe Vault backups now have a dropdown arrow.
- Expand a backup to see its files and folders, original paths, sizes and compression status.
- Restore an individual item or the entire backup.

### Operation History
- Safe Vault backup creation and verification are recorded.
- Safe Delete completion records whether a verified vault copy exists or the Recycle Bin was used.
- Safe Vault restores are recorded as recovery operations.
- Recycle Bin recovery remains independent of Safe Vault.

### Storage Analyser improvements
- Skips protected system locations such as Windows, Program Files, ProgramData, WinSxS, System32, Recovery, System Volume Information, `$Recycle.Bin`, AppData and Windows.old.
- Skips system files and reparse points by default.
- Scans finish faster because large system and cache trees are no longer walked.
- Added file-type breakdown: Videos, Photos, Music, Documents, Archives, Installers and Other.
- Tools auto-start when opened with selected folders.

## 0.1.1 — 9 December 2026

A simpler app, built around clearing a full drive.

### New home screen
- Removed the side menu. The app opens on a big, clear drive picker.
- Added **All Drives** and a large **Analyse Storage** button.
- Added Back, Home, Settings and a light/dark mode switch to the title bar.

### Faster clearing workflow
- After a scan, folders have tick boxes.
- Added **Select all folders**.
- Tools are listed on the right: Duplicate Finder, Batch Renamer, Large File Finder, File Organiser, Folder Links, Recovery and History.
- Tools open with your ticked folders already chosen.
- Duplicate Finder can scan several selected folders at once.
- Added a Back button so you can return to the scan and pick another tool.

### Quick Cleanup
- One-click cleaning for temporary files and safe caches.
- Shows what will be removed and the estimated space before cleaning.
- Skips files that are in use.
- Never touches personal files or the Recycle Bin.
- Shows how much space was recovered when finished.

### More useful scan results
- Added a **What is using your space** breakdown.
- Added right-click actions on folders.

### Simpler and free
- Removed the remaining Pro-upgrade screens. AutoStorage is free.
- Kept the full local history and all working tools available to everyone.

## 0.1.0 — 8 December 2026

- First public preview.
- Storage Analyser, Duplicate Finder, Batch Renamer, File Organiser, Large & Old Files, Folder Links, Recovery, History and Undo.