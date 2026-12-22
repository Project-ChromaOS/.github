<p align="center">
  <img src="https://raw.githubusercontent.com/Project-ChromaOS/.github/main/profile/logo.png" width="144" alt="Project ChromaOS" />
</p>

<h1 align="center">Project ChromaOS</h1>

<p align="center">
  <strong>Universal bare-metal portability layer for running FydeOS (ARM64) and mainline Linux desktops on Android silicon.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Arch-ARM64-blue?style=flat-square" alt="ARM64" />
  <img src="https://img.shields.io/badge/Target-FydeOS%20%2F%20Mainline%20Linux-green?style=flat-square" alt="FydeOS and Mainline Linux" />
  <img src="https://img.shields.io/github/actions/workflow/status/Project-ChromaOS/ChromaOS/ci.yml?style=flat-square&label=ChromaOS%20CI" alt="ChromaOS CI" />
  <a href="https://code002.xyz"><img src="https://img.shields.io/badge/Website-code002.xyz-38bdf8?style=flat-square" alt="Website" /></a>
  <a href="https://github.com/Project-ChromaOS/docs"><img src="https://img.shields.io/badge/Docs-EN%20%2F%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-purple?style=flat-square" alt="Docs" /></a>
  <a href="https://github.com/Project-ChromaOS/.github/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MITNC--1.0-red?style=flat-square" alt="License: MITNC-1.0" /></a>
  <img src="https://img.shields.io/badge/QQ%20Group-1092274657-12B7F5?style=flat-square" alt="QQ Group 1092274657" />
</p>

Named after *chroma* (the etymological root of Chromium), **Project ChromaOS** decouples upstream desktop OS payloads from mobile SoC enablement — turning an unmodified **FydeOS for VMware (ARM64)** disk image into a verifiable bare-metal release across unlocked ARM64 tablets and phones without rebuilding hundreds of gigabytes of ChromiumOS userland per device.

## Why Project ChromaOS?

- **Zero Source Recompilation of ChromiumOS**: Dynamically adapts official VMware ARM64 images using runtime ELF & config patchers (`libbrillo-storage.so` loop partition minor shift, `dlcservice` proxy, `chromeos_startup` wrapper, ARC++ `binderfs`/`vkms`).
- **KVM-Free Native Linux Container (`cros-container`)**: Implements ChromeOS's Crostini D-Bus stack (`DlcService`, `VmConcierge`, `VmCicerone`, `Seneschal`, `vsh`) via `unshare` + `pivot_root` with host GPU Vulkan/Wayland and `xwayland-run` acceleration.
- **Universal Boot & Storage (`UEFI-ChromaOS` + static `initramfs`)**: Supports non-destructive Android `boot.img` Visor dual-boot (`win_data` NTFS, `userdata` ext4/f2fs) as well as standalone GPT USB/NVMe/SD images.
- **Modular Multi-Device Architecture**: Shared SoC GPU profiles (`soc/qcom-adreno`, `soc/generic-drm`), deduplicated chipset `firmware` pools, and declarative `device.yaml` board packages.

## Architecture

```mermaid
flowchart LR
  Build["build (./compile.sh)"] --> Core["ChromaOS (initramfs + patchers + soc/)"]
  Build --> FW["firmware (common / wlan / soc / board)"]
  Build --> Kernel["linux-chromaos (Image + DTB + modules)"]
  Build --> UEFI["UEFI-ChromaOS (Mu-Silicium + Visor)"]
  Build --> Dev["device-<vendor>-<codename>"]
  Core --> CC["cros-container (Debian 13 + Vulkan + Xwayland)"]
  Core --> Out["Verified Release (esp/ + fydeos.img / raw GPT)"]
```

## Repositories

| Repository | Purpose | Status |
| :--- | :--- | :--- |
| [`build`](https://github.com/Project-ChromaOS/build) | Unified multi-device build system (`compile.sh`) & Docker workspace orchestrating all repos | [![CI](https://github.com/Project-ChromaOS/build/actions/workflows/ci.yml/badge.svg)](https://github.com/Project-ChromaOS/build/actions/workflows/ci.yml) |
| [`ChromaOS`](https://github.com/Project-ChromaOS/ChromaOS) | Universal bare-metal builder, dynamic binary/container patchers, `initramfs`, and SoC GPU layers | [![CI](https://github.com/Project-ChromaOS/ChromaOS/actions/workflows/ci.yml/badge.svg)](https://github.com/Project-ChromaOS/ChromaOS/actions/workflows/ci.yml) |
| [`firmware`](https://github.com/Project-ChromaOS/firmware) | Deduplicated shared wireless, SoC, and board `/lib/firmware` repository | [![CI](https://github.com/Project-ChromaOS/firmware/actions/workflows/ci.yml/badge.svg)](https://github.com/Project-ChromaOS/firmware/actions/workflows/ci.yml) |
| [`cros-container`](https://github.com/Project-ChromaOS/cros-container) | Native `pivot_root` + namespace Debian 13 Linux container daemon with automatic rootfs bootstrap | [![CI](https://github.com/Project-ChromaOS/cros-container/actions/workflows/ci.yml/badge.svg)](https://github.com/Project-ChromaOS/cros-container/actions/workflows/ci.yml) |
| [`UEFI-ChromaOS`](https://github.com/Project-ChromaOS/UEFI-ChromaOS) | UEFI (`Mu-Silicium` + `selector` + Visor boot manager, from [`android_device_xiaomi_piano-uefi`](https://github.com/xiaomi-pad-8-pro-development/android_device_xiaomi_piano-uefi)) | [![UEFI Builder (piano)](https://github.com/Project-ChromaOS/UEFI-ChromaOS/actions/workflows/build.yml/badge.svg)](https://github.com/Project-ChromaOS/UEFI-ChromaOS/actions/workflows/build.yml) |
| [`linux-chromaos`](https://github.com/Project-ChromaOS/linux-chromaos) | Near-mainline Linux (`v7.4-rc6`) kernel tree, DTS files, layered `.config` fragments & `package-chroma.sh` | [![CI](https://github.com/Project-ChromaOS/linux-chromaos/actions/workflows/ci.yml/badge.svg)](https://github.com/Project-ChromaOS/linux-chromaos/actions/workflows/ci.yml) |
| [`device-xiaomi-piano`](https://github.com/Project-ChromaOS/device-xiaomi-piano) | Reference bring-up for **Xiaomi Pad 8 Pro (`piano`)** | [![CI](https://github.com/Project-ChromaOS/device-xiaomi-piano/actions/workflows/ci.yml/badge.svg)](https://github.com/Project-ChromaOS/device-xiaomi-piano/actions/workflows/ci.yml) |
| [`docs`](https://github.com/Project-ChromaOS/docs) | Architecture, multi-device porting handbook & troubleshooting ([EN](https://github.com/Project-ChromaOS/docs/blob/main/README.md) / [简体中文](https://github.com/Project-ChromaOS/docs/blob/main/zh-CN/README.md)) | [![Docs](https://github.com/Project-ChromaOS/docs/actions/workflows/ci.yml/badge.svg)](https://github.com/Project-ChromaOS/docs/actions/workflows/ci.yml) |
| [`website`](https://github.com/Project-ChromaOS/website) | Official project landing page hosted at [**`code002.xyz`**](https://code002.xyz) | [![Cloudflare Pages](https://img.shields.io/badge/Hosted-code002.xyz-F38020?style=flat-square)](https://code002.xyz) |

## Quick Start

```bash
git clone https://github.com/Project-ChromaOS/build.git && cd build
./compile.sh BOARD=xiaomi-piano TASK=sync
./compile.sh BOARD=xiaomi-piano TASK=validate
sudo ./compile.sh BOARD=xiaomi-piano TASK=image VMWARE=/path/to/chromiumos.vmdk
sudo ./compile.sh BOARD=xiaomi-piano TASK=verify
```

## Reference Hardware — Xiaomi Pad 8 Pro (`piano` / `sm8750`)

- **Compute & GPU**: Snapdragon 8 Elite (`sm8750`), Adreno 830 via open-source `drm/msm` + Mesa Turnip/Freedreno (`soc/qcom-adreno`)
- **Display & Touch**: Novatek NT36532 dual-DSI (`3200x2136` @ 144 Hz) + `nt36532e_thp` (`piano-touchd`)
- **Connectivity & Audio**: WCN7860 Wi-Fi 7 (`ath12k_wifi7_pci`) / Bluetooth (`hci_uart`), ADSP + 4x Foursemi FS19xx UCM2
- **Peripherals & Containers**: Nanosic WN8030 keyboard/pen dock, Iris VPU35, `cros-container` (Vulkan + Xwayland), and `ARC++` (`binderfs` + `vkms`)

## Sponsors

Special thanks to [**Jtti**](https://www.jtti.cc) for generously sponsoring the Hong Kong cloud server infrastructure powering Project ChromaOS's signed RPM/DNF package mirror ([`repo.code002.xyz`](https://repo.code002.xyz)).

## Community

- **Website (官网)**: [https://code002.xyz](https://code002.xyz)
- **QQ Group (交流群)**: `1092274657`
