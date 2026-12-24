# VV Media Backup

<img src="screenshots/icon.png" width="96" alt="VV Media Backup icon">

**Back up your Plex data on a WD My Cloud — one button, encrypted file.**

Plex on a WD My Cloud has no usable backup: you cannot export the database, libraries, posters or watch history. VV Media Backup is a small native OS5 app that does exactly that — it safely stops Plex, packs its data into one password-encrypted `.vvmb` file you download to your computer, and starts Plex again. Restore puts everything back, with checks before anything is touched.

> The backup contains Plex data only, not your videos and photos. The linked folders with videos and photos must still exist on the NAS when you restore. This program is not affiliated with, endorsed or supported by Plex Inc. or Western Digital. Plex, WD and My Cloud are trademarks of their respective owners, mentioned only to describe compatibility. It backs up your own data on your own device and does not bypass Plex Pass or any other restriction.

Česky: [README.cs.md](README.cs.md)

## Features
- One-button backup with progress, speed and time estimate; Plex stops safely and starts again by itself.
- Encrypted backup (AES-256, your password). Forgotten password = the backup cannot be restored.
- Restore with checks: checksum, password, Plex version and that library folders still exist. Old data is put back automatically if restore fails.
- Web interface on port 34500, password protected, English/Czech/Slovak. Home network only.

## Supported WD My Cloud models (OS5)
WD Cloud, WD My Cloud, WD My Cloud Mirror, My Cloud EX2 Ultra, WD My Cloud EX2100/EX4100, DL2100/DL4100, My Cloud PR2100/PR4100. No Windows or Linux version.

## Download and guide
https://www.vvucet.cz/telka/forum/iptv-nas-server/271/

VV Media Backup is freeware, provided "as is" without any warranty, express or implied. To the fullest extent permitted by law, the author is not liable for any damage, data loss or other direct or indirect consequences; you use it entirely at your own risk. Back up your data in another way as well.

This repository is the project's presentation page only. Source code is not published here.
