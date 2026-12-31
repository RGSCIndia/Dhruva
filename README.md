<picture>
  <source media="(prefers-color-scheme: dark)" srcset="branding/dhruva-logo-white.svg">
  <img alt="DHRUVA. A REGEL Product. Hash Calculation & Verification" src="branding/dhruva-logo-full-color.svg" width="460">
</picture>

# DHRUVA

**Prove your evidence has not changed.** DHRUVA is a free hash calculation and verification tool for Windows, macOS and Linux.

## Install

**Windows** (PowerShell)

```powershell
irm https://github.com/RGSCIndia/dhruva/releases/latest/download/install.ps1 | iex
```

**macOS and Linux** (Terminal)

```sh
curl -fsSL https://github.com/RGSCIndia/dhruva/releases/latest/download/install.sh | sh
```

You can also download an installer from the [latest release](https://github.com/RGSCIndia/dhruva/releases/latest): `.exe` for Windows, `.dmg` for macOS (Apple silicon and Intel), and `.deb` or `.AppImage` for 64-bit Linux.

**Requirements:** 64-bit Windows, macOS 12 or later, or 64-bit Intel/AMD Linux such as Ubuntu 22.04, Debian 12 or later.

DHRUVA is not yet signed with a paid Apple or Microsoft certificate, so a file downloaded in a browser shows a warning:

- **Windows:** click **More info**, then **Run anyway**.
- **macOS:** try to open DHRUVA once, then go to **System Settings > Privacy & Security** and click **Open Anyway**.

Every release includes a `SHA256SUMS` file, so you can check a download before you open it.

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
