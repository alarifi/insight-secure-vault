<div align="center">
  <img src="./docs/assets/insight-secure-vault-github-banner.png" alt="INSIGHT Secure Vault & FolderLocker Banner" width="100%" />
  <h1>INSIGHT Secure Vault & FolderLocker (v1.2.5 (Pre-release))</h1>
  <p><strong>Windows File & Folder Locking, Visibility Control & Encryption Utility</strong></p>
  <p>
    <a href="./README.ar.md">العربية</a> ·
    <a href="https://software.insight-ye.com/software/insight-secure-vault">Official Product Page</a> ·
    <a href="https://github.com/alarifi/insight-secure-vault/releases">GitHub Releases</a>
  </p>
</div>

---

## Overview & Problem Solved
Helps restrict unauthorized local access to sensitive folders on shared Windows PCs.

- **Version & Status:** `v1.2.5 (Pre-release)` — **Pre-release** (Released `2026-11-03`)

## Key Features
- Folder hiding and Windows ACL permission locking.
- File encryption workflows (distinguished from simple folder hiding).
- Free Evaluation Pre-release (v1.2.5) and Commercial Pro licensing.

## Practical Use Cases
- Preventing casual browsing of personal folders on a shared Windows account.

## Interface Screenshots
- Official UI screenshots will be synced to `docs/screenshots/` upon repository rollout.

## Direct Downloads & Integrity Verification
| Edition | Download Link | File Size | SHA-256 Checksum |
|---|---|---|---|
| **Setup Installer** | [INSIGHT_Secure_Vault_Setup_v1.2.5_Free.exe](https://github.com/alarifi/insight-secure-vault/releases/download/v1.2.5/INSIGHT_Secure_Vault_Setup_v1.2.5_Free.exe) | 9.43 MB (9,891,286 bytes) | `9c129636585f725db821d361691578ec5103940a75cdb01bef28faa85775f2ea` |

> **Note:** SHA-256 verifies file integrity against corruption or tampering; it is **not** an Authenticode digital signature. Executables are currently unsigned.

## System Requirements
Windows 10 / 11 (x64) · NTFS recommended for ACL permission locking.

## Installation
Download `INSIGHT_Secure_Vault_Setup_v1.2.5_Free.exe`, verify SHA-256, and install.

## Quick Usage Guide
Set a master password, store your recovery backup safely, and add folders to lock or encrypt.

## Known Limitations & Warnings
IMPORTANT: v1.2.5 is a Pre-release build. Folder hiding and ACL locking differ from cryptographic encryption; ACL permissions do not apply identically on exFAT/FAT32 external drives. Losing your password or recovery key may permanently prevent access to encrypted data. No independent third-party security audit has been completed; executable is unsigned.

## Frequently Asked Questions
**Q: Does ACL locking work on exFAT USB drives?**
No, Windows ACL permissions require NTFS; use encryption or NTFS drives.


## License & Privacy
- **License:** Free evaluation build / Commercial Pro ($14.99).
- **Privacy:** Encryption keys and folder operations stay local.

## Support & Official Website
- **Official Website:** [https://software.insight-ye.com/software/insight-secure-vault](https://software.insight-ye.com/software/insight-secure-vault)
- **Issue Tracker:** [GitHub Issues](https://github.com/alarifi/insight-secure-vault/issues)
