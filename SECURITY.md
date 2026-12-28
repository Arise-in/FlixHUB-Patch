# Security Policy

## Supported Versions

Only the latest stable releases of **FlixHUB TV** and **FlixHUB Mobile** receive security fixes and engine updates:

| Edition | Supported Version |
| :--- | :--- |
| **FlixHUB TV** | `v1.7.0` |
| **FlixHUB Mobile** | `v1.4.0` |

## Built-In Safety Protections

- **16 KB Native Memory Alignment:** `libflixcore.so` is compiled with 16 KB ELF `PT_LOAD` alignment for Android 15/16 compatibility.
- **Hardened WebViews:** Embedded video/verification WebViews disable file access, content access, universal file URL access, and unsafe popup windows.
- **HTTPS-First Networking:** Cleartext traffic is disabled globally (`127.0.0.1`/`localhost` loopback only for local adaptive proxying).
- **Backup & Export Restrictions:** `allowBackup="false"` and non-exported internal update receivers prevent external hijacking.
- **Signed In-App Updates:** Official OTA manifests are verified cryptographically before launching the Android package installer.

## Reporting a Vulnerability

**Please do not open a public GitHub issue for security vulnerabilities.**

Instead, contact the maintainers directly via the [FlixHUB Discord](https://discord.gg/2DNcKaxqY) (DM a maintainer/admin) with:
- Affected edition and version
- Steps to reproduce or proof of concept
- Potential impact

We will acknowledge reports promptly and coordinate a fix before public disclosure.
