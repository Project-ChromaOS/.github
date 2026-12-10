# Security Policy

## Scope & Supported Versions

Security fixes apply to the `main` branch of active **Project ChromaOS** repositories (`ChromaOS`, `build`, `cros-container`, `UEFI-ChromaOS`, `linux-chromaos`, `firmware`, and `device-*`).

## Hardware & Bootloader Warning

Porting desktop operating systems to Android hardware requires an **unlocked bootloader** and modifying boot/system partitions:

- Always back up `boot`, `dtbo`, `persist`, and user data before flashing.
- Only test custom `boot-uefi.img` payloads via `fastboot boot` before installing persistently.
- Binary patchers (`common/patchers.py`) transform official VMware disk images locally — Project ChromaOS never distributes proprietary ChromiumOS binaries.

## Reporting a Vulnerability

Please report security issues privately via **GitHub Security Advisories** on the affected repository (or open an issue marked `[Security]` if non-sensitive).
