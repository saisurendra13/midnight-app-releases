# Midnight releases

Update packages for the Midnight desktop app. Midnight checks `latest.json` in
this repository and installs new versions from the releases here.

This repository holds **no source code** and **no user data**.

## What is in here

- `latest.json` - the update feed every Midnight reads
- `CHANGELOG.md` - what changed in each version
- [Releases](https://github.com/saisurendra13/midnight-app-releases/releases) -
  the Windows update package (`Midnight-<ver>-win.zip`) and its checksums

## How the update works

Midnight checks the feed at start and every 30 minutes. When a newer version is
listed:

1. A button appears at the top: **Update 1.0.4 - Download**.
2. It downloads in the background and shows the percentage.
3. The button becomes **Restart**; the update is installed on restart.
4. If the new version fails to start twice, Midnight puts the previous version
   back by itself.

Your projects, packs and settings are never touched by an update.

## If you are verifying a download

Every release lists a SHA-256. In PowerShell:

```powershell
Get-FileHash .\Midnight-1.0.4-win.zip -Algorithm SHA256
```

Compare it with `assets.win.sha256` in `latest.json`. If they differ, do not run
the file.

## Requirements

- Windows 10 or 11, 64-bit
- About 4 GB free disk for an update, 20 GB recommended overall
- The app is unsigned; Windows SmartScreen may ask you to confirm the first run

## Rolling back

Midnight keeps the previous version in `.backup-<version>` inside the install
folder and reverts by itself if a new build fails to start twice. A manual
rollback is `undo.cmd` in the install folder.

## Copyright

Midnight is proprietary software. See `LICENSE` inside the app. Do not
redistribute the packages outside the intended users.
