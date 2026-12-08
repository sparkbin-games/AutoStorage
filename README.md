# AutoStorage

### [Download AutoStorage](https://autostorage.web.app/#download) · [Website](https://autostorage.web.app)

**Your files, finally in order.** A friendly Windows 11 program that shows what is using your space, finds extra copies of files, and helps you tidy folders. You see every change before it happens.

**AutoStorage is free forever.** Every feature is included. No account, no subscription, no licence key.

[![Download for Windows 11](https://img.shields.io/badge/Download-Windows%2011-2faee8?style=for-the-badge&logo=windows11&logoColor=white)](https://autostorage.web.app/#download)

![AutoStorage preview](https://autostorage.web.app/assets/img/app-preview.png)

## What it does

- **Storage Analyser** — see which folders and files use the most space, with live folder sizes while the scan runs.
- **Duplicate Finder** — find true copies by content, keep at least one copy, and remove the extras safely.
- **File Organiser** — sort files into folders by type, year, month or size, manually or automatically while the app is open.
- **Batch Renamer** — find and replace, add numbering, change case, insert text, or use regular expressions.
- **Large & Old Files** — find the biggest files and the ones you may have forgotten about.
- **Folder Link Manager** — move a folder to another drive and leave a Windows junction so old shortcuts keep working.
- **Operation History** — see what happened, with the full local history, and undo moves and renames.
- **Recovery** — restore files AutoStorage deleted to the Recycle Bin after verifying they are still there.

## Safe by default

- Every change is previewed before anything moves, renames or is removed.
- Deleted files go to the Windows Recycle Bin by default.
- Names are never silently overwritten.
- Permanent deletion is explicit and clearly warned about.
- Scans never follow junctions or symbolic links unless you enable it.
- No telemetry, no account and no uploads of file names or contents.

## Download

**[Download the latest release](https://github.com/sparkbin-games/AutoStorage/releases/latest)** — one program file, `AutoStorage.exe`, about 95 MB.

1. Download `AutoStorage.exe`.
2. If Windows warns you, choose **Keep**. The app is new and unsigned, so SmartScreen may warn you.
3. Double-click it. There is no installer and no account.

AutoStorage keeps its settings and history in an `AppData` folder next to the program.

### Verify the download

SHA-256 for version 1.1.2:

```text
9B2696379EA74068C3CFBD5736B507EE12A2BBF4D0999BC44A996A3CBC4556F7
```

In PowerShell:

```powershell
Get-FileHash .\AutoStorage.exe -Algorithm SHA256
```

You can also [check this fingerprint on VirusTotal](https://www.virustotal.com/gui/search/9B2696379EA74068C3CFBD5736B507EE12A2BBF4D0999BC44A996A3CBC4556F7).

## Requirements

- Windows 11 (x64)
- No installer, no administrator rights for normal use
- The program is unsigned; Windows may show a SmartScreen warning

## Links

- **Website:** [autostorage.web.app](https://autostorage.web.app)
- **Features:** [autostorage.web.app/features](https://autostorage.web.app/features)
- **Download:** [autostorage.web.app/#download](https://autostorage.web.app/#download)
- **All releases:** [github.com/sparkbin-games/AutoStorage/releases](https://github.com/sparkbin-games/AutoStorage/releases)