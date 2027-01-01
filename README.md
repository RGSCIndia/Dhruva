<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RGSCIndia/Dhruva/assets/dhruva-logo-white.svg">
  <img alt="DHRUVA. A REGEL Product. Hash Calculation & Verification" src="https://raw.githubusercontent.com/RGSCIndia/Dhruva/assets/dhruva-logo-full-color.svg" width="460">
</picture>

# DHRUVA

**Prove your evidence has not changed.** DHRUVA is a free hash calculation and verification tool for Windows, macOS and Linux.

## Install

| System | Download | Works on |
|---|---|---|
| Windows | [DHRUVA_0.1.0_x64-setup.exe](https://github.com/RGSCIndia/dhruva/releases/latest/download/DHRUVA_0.1.0_x64-setup.exe) | 64-bit Windows |
| macOS | [DHRUVA_0.1.0_universal.dmg](https://github.com/RGSCIndia/dhruva/releases/latest/download/DHRUVA_0.1.0_universal.dmg) | macOS 12 or later, Apple silicon and Intel |
| Linux | [DHRUVA_0.1.0_amd64.deb](https://github.com/RGSCIndia/dhruva/releases/latest/download/DHRUVA_0.1.0_amd64.deb) | 64-bit Ubuntu 22.04, Debian 12 or later |

DHRUVA is not yet signed with a paid Apple or Microsoft certificate, so Windows and macOS show a warning the first time.

- **Windows:** open the file. If Windows says it protected your PC, click **More info**, then **Run anyway**.
- **macOS:** open the file and drag DHRUVA to Applications. Open DHRUVA once and close the warning. Then go to **System Settings > Privacy & Security** and click **Open Anyway**.
- **Linux:** open the file and click **Install**, or run `sudo apt install ./DHRUVA_0.1.0_amd64.deb` in the folder you downloaded it to.

To check a download first, calculate its SHA256 and compare it with the one in [SHA256SUMS](https://github.com/RGSCIndia/dhruva/releases/latest/download/SHA256SUMS):

- **Windows (PowerShell):** `Get-FileHash .\DHRUVA_0.1.0_x64-setup.exe`
- **macOS:** `shasum -a 256 DHRUVA_0.1.0_universal.dmg`
- **Linux:** `sha256sum DHRUVA_0.1.0_amd64.deb`

## What it does

- **Hashes** files, folders, whole disks and the disks inside E01 and raw forensic images.
- **Supports** MD5, SHA1, SHA256, SHA384, SHA512, SHA3-256, SHA3-512 and BLAKE3.
- **Verifies** evidence later, and lists what was changed, removed, added or could not be read.
- **Saves** every hash it calculates, and makes a PDF report of the ones you choose.
- **Keeps** an activity log that shows if it has been altered.

DHRUVA only opens evidence for reading. Use a write blocker as well, because reading a disk can still update last-access times.

## About

DHRUVA is free to use and closed source. This repository holds the installers, not the source code.

DHRUVA is part of BRAHMANDA, the cybersecurity investigation and intelligence ecosystem by [Regel Global Security Consultants LLP](https://regelsecurity.com). Questions: info@regelsecurity.com

**From Chaos to Control**
