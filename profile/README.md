<p align="center">
  <img src="https://raw.githubusercontent.com/Project-ChromaOS/.github/main/profile/logo.png" width="144" alt="Project ChromaOS" />
</p>

<h1 align="center">Project ChromaOS</h1>

<p align="center"><strong>Bare-metal desktop operating systems on Android silicon.</strong></p>

Named after *chroma* (the etymological root of Chromium), **Project ChromaOS** decouples upstream desktop OS payloads from mobile SoC enablement — allowing unlocked Android tablets and phones to boot unmodified **FydeOS for VMware (ARM64)** builds and mainline Linux desktops natively on bare metal.

## Architecture

Instead of rebuilding gigabytes of ChromiumOS userland from source for every single device, Project ChromaOS separates the stack into four portable layers:

1. **Upstream OS Payload**: Official **FydeOS for VMware (ARM64)** `.vmdk` / `.ova` userland images (or mainline Linux rootfs), converted into a bare-metal disk image.
2. **Unified Boot Layer ([`UEFI-ChromaOS`](https://github.com/Project-ChromaOS/UEFI-ChromaOS) + Universal `initramfs`)**: Device UEFI firmware (`Mu-Silicium` + `selector` + **Visor** based on [`android_device_xiaomi_piano-uefi`](https://github.com/xiaomi-pad-8-pro-development/android_device_xiaomi_piano-uefi), or standalone `systemd-boot` BLS) paired with a command-line-driven `initramfs` supporting NTFS dual-boot (`win_data`), Android `userdata` (`ext4`/`f2fs`), and dedicated GPT partitions.
3. **Near-Mainline SoC & GPU Layer**: Shared SoC kernel trees (`linux-chromaos`, etc.) and GPU userland overlays (Mesa Turnip / Freedreno / `minigbm`).
4. **Device Packages (`device-<vendor>-<codename>`)**: Declarative `device.yaml`, Device Trees, firmware manifests, ALSA UCM2 configs, and userspace hardware helpers.

## Repositories

| Repository | Purpose |
| :--- | :--- |
| [`build`](https://github.com/Project-ChromaOS/build) | Unified multi-device build system (`compile.sh`) & Docker workspace orchestrating all repos |
| [`ChromaOS`](https://github.com/Project-ChromaOS/ChromaOS) | Universal bare-metal builder, dynamic binary/container patchers, `initramfs`, and SoC GPU layers |
| [`firmware`](https://github.com/Project-ChromaOS/firmware) | Deduplicated shared wireless, SoC, and board `/lib/firmware` repository |
| [`cros-container`](https://github.com/Project-ChromaOS/cros-container) | Native `pivot_root` + namespace Debian 13 Linux container daemon with automatic rootfs bootstrap |
| [`UEFI-ChromaOS`](https://github.com/Project-ChromaOS/UEFI-ChromaOS) | UEFI (`Mu-Silicium` + `selector` + Visor boot manager, from [`android_device_xiaomi_piano-uefi`](https://github.com/xiaomi-pad-8-pro-development/android_device_xiaomi_piano-uefi)) |
| [`linux-chromaos`](https://github.com/Project-ChromaOS/linux-chromaos) | Near-mainline Linux kernel tree & layered SoC/device `.config` fragments |
| [`device-xiaomi-piano`](https://github.com/Project-ChromaOS/device-xiaomi-piano) | Reference bring-up for **Xiaomi Pad 8 Pro (`piano`)** |
| [`docs`](https://github.com/Project-ChromaOS/docs) | Architecture, multi-device porting handbook & troubleshooting (EN / 简体中文) |

## Reference Hardware

- **Xiaomi Pad 8 Pro (`xiaomi-piano` / SM8750)**: First reference bring-up booting FydeOS 23.1 natively with Adreno 830 (`msm` + Mesa Turnip), WCN7860 Wi-Fi/BT, Novatek NT36532 display/touch, ADSP audio, and Nanosic keyboard/pen dock.
