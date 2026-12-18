# PigeonLoft — Releases

This repository distributes official Windows installers for **PigeonLoft**, an offline-first desktop loft manager for racing pigeons (pedigrees, breeding clutches, health/vaccination records, race results, offline maps, and calculators).

## Download

Get the latest Windows installer from the [**Releases** page](https://github.com/Joerndm/PigeonLoft-releases/releases/latest):

- **`PigeonLoft-Setup.exe`** — per-user Windows installer (64-bit)
- **`PigeonLoft-Setup.exe.sha256`** — SHA-256 checksum for integrity verification

## Install or Upgrade

1. Download **`PigeonLoft-Setup.exe`** (and optionally **`PigeonLoft-Setup.exe.sha256`**).
2. *(Optional)* Verify the checksum in PowerShell:
   ```powershell
   (Get-FileHash .\PigeonLoft-Setup.exe -Algorithm SHA256).Hash.ToLower()
   Get-Content .\PigeonLoft-Setup.exe.sha256
   ```
   Both hashes should match identically.
3. Run **`PigeonLoft-Setup.exe`**. It installs per-user into `%LOCALAPPDATA%\Programs\PigeonLoft` (no administrator rights required).
4. **Upgrading:** Existing loft data in `%APPDATA%\PigeonLoft` is preserved automatically during upgrades and is never removed by uninstalling. Starting with **v1.6.6**, PigeonLoft can also check for updates and download/verify the installer directly from **Settings → Data** (strictly disabled in Offline Mode).

## Feedback & Issues

Bug reports and feature requests can be opened in the [**Issues**](https://github.com/Joerndm/PigeonLoft-releases/issues) tab of this repository.

## Source Code & Distribution Notice

This repository contains **binary installer distributions only**; the PigeonLoft source code is maintained privately.
