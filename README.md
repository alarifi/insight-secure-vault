<div align="center">
  <img src="./docs/assets/insight-secure-vault-github-banner.png" alt="INSIGHT Secure Vault Banner" width="100%" />
  <br />
  <img src="./docs/assets/app-icon.png" alt="INSIGHT Secure Vault Icon" width="72" />
  <h1>INSIGHT Secure Vault v1.3.0</h1>
  <p><strong>Native Windows File & Folder Protection, Locking, Hiding & Encryption Utility</strong></p>
  <p>
    <a href="./README.ar.md">العربية</a> ·
    <a href="https://software.insight-ye.com/">Official Website</a> ·
    <a href="https://github.com/alarifi/insight-secure-vault/releases">GitHub Releases</a> ·
    <a href="https://github.com/InsightSoftwareHub">Insight Software Hub</a>
  </p>
</div>

---

## Overview

**INSIGHT Secure Vault** is a lightweight native Windows (C++20 / Win32) desktop application for locking, hiding, and encrypting sensitive files and folders locally. It runs with a dedicated background Windows service (`LocalSystem`), a bilingual English/Arabic interface, and a modern dark/light desktop theme.

- **Current Release:** `v1.3.0` (`2026-12-24`)
- **Distribution:** Windows Setup Installer (`x64`) only. *(No portable edition is published for v1.3.0.)*
- **Publisher:** [Insight Software Hub](https://github.com/InsightSoftwareHub) / [alarifi](https://github.com/alarifi)

## What's New in v1.3.0

- **Modern Enterprise Dark UI Redesign:** Deep navy/charcoal theme with emerald accents, integrated draggable title bar (Minimize / Maximize / Close), flat vector icons, and a refined navigation sidebar.
- **Two-Column Vault & Security Settings:** Registry-backed toggle switches (Windows startup & Explorer context menu), language selector, license status, theme mode switch, per-field password visibility toggles, and a live 4-segment password strength indicator.
- **Faster Performance & Responsive UI:** Added incremental session synchronization (`GuardSession::Sync`) so locking/unlocking an item no longer re-closes and re-opens unchanged folders. Heavy lock/hide/unlock/show operations now run on a background thread with a loading overlay.
- **Safer Record Removal:** The **Remove** button stays disabled for items that still exist on disk (locked, hidden, or encrypted) and activates only for missing/orphaned records.
- **Built-in Update Checker:** Checks GitHub Releases asynchronously over `WinHTTP` and opens the download page when a newer release is available.
- **Login Screen Fix:** Removed fixed clipping masks on the login hero artwork for clean display across window sizes.

## Key Features

- **File & Folder Encryption:** Authenticated `.isv` container encryption using Windows CNG (`AES-256` + `HMAC-SHA256`) with `PBKDF2-HMAC-SHA256` key derivation.
- **Folder & File Hiding / ACL Locking:** Visibility control and NTFS permission locking (with automatic vault fallback on `FAT32` / `exFAT` USB drives).
- **Fortified Local Database & Credentials:** Random 128-bit salts with `PBKDF2-HMAC-SHA256` (310,000 iterations), `AES-256-GCM` database envelope, `DPAPI` protection, and a Recovery Key workflow.
- **Client-Service Guard Architecture:** Local named-pipe IPC secured with ACLs, process-path verification, nonces, monotonic counters, and `HMAC-SHA256` signatures.
- **Behavioral Protection Center:** Includes canary files, activity monitoring, temporary process suspension on suspicious burst activity, and bounded rollback staging.
- **Bilingual Native UI:** Clean English and Arabic interface with Dark and Light modes.

## Interface Screenshots

<div align="center">
  <p><strong>Vault & Security Settings (v1.3.0)</strong></p>
  <img src="./docs/screenshots/settings-dark.jpg" alt="INSIGHT Secure Vault v1.3.0 Settings Screen" width="90%" />
  <br /><br />
  <p><strong>Login Screen (v1.3.0)</strong></p>
  <img src="./docs/screenshots/login-screen.jpg" alt="INSIGHT Secure Vault v1.3.0 Login Screen" width="90%" />
</div>

## Download & Integrity Verification

| Edition | Download | File Size | SHA-256 Checksum |
| :--- | :--- | :--- | :--- |
| **Windows Setup Installer (x64)** | [INSIGHT_Secure_Vault_Setup_v1.3.0_Free.exe](https://github.com/alarifi/insight-secure-vault/releases/download/V1.3.0/INSIGHT_Secure_Vault_Setup_v1.3.0_Free.exe) | 9.46 MB (9,918,934 bytes) | `130A1E151DDFC57A2F7D12EAE9E6B618249F4CF9CD0947A6DFC1E9587F309747` |

> **Verification Note:** SHA-256 confirms file integrity against corruption or tampering; it is **not** an Authenticode digital signature. The installer and binaries are currently **unsigned**, so Windows SmartScreen may show a reputation warning.

## System Requirements

- Windows 10 or Windows 11 (**64-bit x64** only).
- Administrator permission to install and start the Windows protection service.
- `NTFS` recommended for ACL locking (encryption and hidden vaulting also support `exFAT` / `FAT32` USB drives).
- Free disk space proportional to the size of encrypted items.

## Installation & Quick Start

1. Download `INSIGHT_Secure_Vault_Setup_v1.3.0_Free.exe` from the [Releases page](https://github.com/alarifi/insight-secure-vault/releases).
2. *(Optional)* Verify the SHA-256 checksum using PowerShell:
   ```powershell
   Get-FileHash .\INSIGHT_Secure_Vault_Setup_v1.3.0_Free.exe -Algorithm SHA256
   ```
3. Run the installer and follow the setup steps.
4. On first launch, create a strong master password and save your **Recovery Key** in a safe place.
5. Before uninstalling, restore all protected items and connect any external drives containing protected vaults.

## Important Limitations

- This application is **not** a replacement for Microsoft Defender, full antivirus software, or regular offline backups.
- Simple hiding and NTFS ACL locking differ from cryptographic encryption; use full encryption for protection against offline/external-OS access.
- Losing both your master password and Recovery Key may permanently prevent access to encrypted data.
- No kernel minifilter driver is included in v1.3.0.

## Privacy & Links

- **Privacy:** Encryption keys, master password verification, and folder operations remain local on your device. No telemetry or adware is bundled.
- **Official Website:** https://software.insight-ye.com/
- **Organization:** https://github.com/InsightSoftwareHub
- **Maintainer:** https://github.com/alarifi
- **Issues & Feedback:** [GitHub Issues](https://github.com/alarifi/insight-secure-vault/issues)
