# Baseline installer mirror

Official unmodified Windows installers used by the Baseline software catalog.

Files are published as GitHub release assets because the largest installers exceed the git file size limit.
The catalog program downloads them from the latest release and verifies the SHA-256 hash from
`manifest.json`.

## Contents

- Steam, Discord, Telegram
- 7-Zip, WinRAR, VLC
- Firefox, Chrome
- Git, Visual Studio Code, Notepad++
- OBS Studio, Spotify
- PowerToys, ShareX, qBittorrent
- HWiNFO, CrystalDiskInfo

## Integrity

`manifest.json` contains the file name, byte size and SHA-256 hash for every asset. Verify a download before
running it.

## Licensing

All installers remain the property of their vendors and are governed by their own licenses. This repository
mirrors the official files without modification. Trademarks belong to their owners. This project is not
affiliated with the vendors. Files are removed on request.
