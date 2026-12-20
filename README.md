# RPGM Player Runtime Packs

## Bahasa Indonesia

Repo ini berisi pack runtime untuk [RPGM Player](https://github.com/pipisss34/rpgm-player), supaya aplikasi utamanya tetap kecil dan engine tambahan hanya diunduh bila dibutuhkan.

Cara install: buka RPGM Player → Pengaturan → Runtime → pilih runtime → Install. Aplikasi menampilkan dialog konfirmasi berisi nama, versi, ukuran, dan lisensi, lalu mengunduh pack dari halaman Releases repo ini dengan progress, kecepatan, dan perkiraan waktu. Setiap pack diverifikasi SHA-256 sebelum dipasang. Tidak perlu install manual, kecuali memakai menu "Install dari file" untuk pack offline.

Daftar runtime ada di [`runtimes.json`](runtimes.json), file yang sama yang dibaca aplikasi. Pack zip tidak disimpan di git, melainkan di [Releases](https://github.com/pipisss34/rpgm-runtimes/releases).

| Runtime | Engine | Status | Lisensi |
|---|---|---|---|
| core-gb (Gambatte) | Game Boy / Game Boy Color (RPG Tsukūru GB/GB2) | beta | GPL-2.0 |
| easyrpg | RPG Maker 2000/2003 | belum tersedia | — |
| rgss | RPG Maker XP/VX/VX Ace | belum tersedia | — |
| core-snes | SNES (Super Dante / Tsukūru 2) | belum tersedia | — |
| core-gba | GBA (RPG Maker Advance) | belum tersedia | — |
| core-ps1 | PS1 (Tsukūru 3/4) | belum tersedia | — |
| core-ds | DS (RPG Maker DS/DS+) | belum tersedia | — |
| core-ps2 | PS2 (RPG Maker 2/3) | belum tersedia | — |
| core-3ds | 3DS (RPG Maker Fes) | belum tersedia | — |
| wolf | Wolf RPG Editor | belum tersedia | — |

Lisensi tiap pack tertulis di manifest dan di dalam pack (`LICENSE` + `SOURCE.txt`). Source code tiap core tersedia di repo asalnya; tautannya ada di field `sourceUrl` manifest dan di `SOURCE.txt` dalam pack. Repo ini tidak berisi ROM, game, atau aset berhak cipta apa pun — runtime saja. Game tetap milik pengguna.

## English

This repository hosts runtime packs for [RPGM Player](https://github.com/pipisss34/rpgm-player), keeping the main app small while extra engines download only when needed.

To install: open RPGM Player → Settings → Runtime → pick a runtime → Install. The app shows a confirmation dialog with the name, version, size, and license, then downloads the pack from this repo's Releases with progress, speed, and ETA. Every pack is SHA-256 verified before installation. Manual installation is only needed for offline packs via "Install from file".

The runtime list lives in [`runtimes.json`](runtimes.json), the same file the app reads. Pack zips are not committed to git; they live in [Releases](https://github.com/pipisss34/rpgm-runtimes/releases).

| Runtime | Engine | Status | License |
|---|---|---|---|
| core-gb (Gambatte) | Game Boy / Game Boy Color (RPG Tsukūru GB/GB2) | beta | GPL-2.0 |
| easyrpg | RPG Maker 2000/2003 | not available yet | — |
| rgss | RPG Maker XP/VX/VX Ace | not available yet | — |
| core-snes | SNES (Super Dante / Tsukūru 2) | not available yet | — |
| core-gba | GBA (RPG Maker Advance) | not available yet | — |
| core-ps1 | PS1 (Tsukūru 3/4) | not available yet | — |
| core-ds | DS (RPG Maker DS/DS+) | not available yet | — |
| core-ps2 | PS2 (RPG Maker 2/3) | not available yet | — |
| core-3ds | 3DS (RPG Maker Fes) | not available yet | — |
| wolf | Wolf RPG Editor | not available yet | — |

Each pack's license is listed in the manifest and inside the pack (`LICENSE` + `SOURCE.txt`). Source code for each core is available from its upstream repository; see the manifest `sourceUrl` field and the pack's `SOURCE.txt`. This repo contains no ROMs, games, or copyrighted assets — runtimes only. Games remain the user's own.
