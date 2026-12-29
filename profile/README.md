<p align="center">
  <img src="https://raw.githubusercontent.com/Project-ChromaOS/.github/main/profile/logo.png" width="144" alt="Project ChromaOS" />
</p>

<h1 align="center">Project ChromaOS</h1>

<p align="center">
  <strong>Desktop Linux (ChromaOS 45 / Fedora 45 ARM64), open-source ChromaVK + PRISM K2 graphics stack, and universal bare-metal portability layer for Android ARM64 silicon.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Arch-ARM64-2563eb?style=flat-square" alt="ARM64" />
  <a href="https://github.com/Project-ChromaOS/OS/releases"><img src="https://img.shields.io/badge/ChromaOS%2045-Fedora%2045%20OOBE-10b981?style=flat-square" alt="ChromaOS 45" /></a>
  <a href="https://github.com/Project-ChromaOS/Mesa-Chromaos"><img src="https://img.shields.io/badge/ChromaVK-27.0.7%20%7C%20Vulkan%201.4-f59e0b?style=flat-square" alt="ChromaVK 27.0.7" /></a>
  <a href="https://huggingface.co/mycode002/Prism-K2.5-Temporal-SR"><img src="https://img.shields.io/badge/PRISM%20K2.5-Temporal--SR%20%2B%20FG--K2-ff8c2a?style=flat-square" alt="PRISM K2.5 Weights" /></a>
  <a href="https://code002.xyz"><img src="https://img.shields.io/badge/Website-code002.xyz-38bdf8?style=flat-square" alt="Website" /></a>
  <a href="https://code002.xyz/wiki/index.php/Devices"><img src="https://img.shields.io/badge/Devices-Wiki-6366f1?style=flat-square" alt="Devices Wiki" /></a>
  <a href="https://repo.code002.xyz"><img src="https://img.shields.io/badge/Mirror-repo.code002.xyz-0ea5e9?style=flat-square" alt="DNF Mirror" /></a>
  <a href="https://github.com/Project-ChromaOS/.github/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-blue?style=flat-square" alt="License: GPL-3.0" /></a>
  <img src="https://img.shields.io/badge/QQ%20Group-1092274657-12B7F5?style=flat-square" alt="QQ Group 1092274657" />
</p>

**Project ChromaOS** brings native desktop Linux to modern Snapdragon / ARM64 tablets and phones without proprietary downstream `kgsl-3d0` blobs — combining a standalone **ChromaOS 45 (Fedora 45 `aarch64`)** distribution with GPG-signed DNF updates, our open-source **Mesa ChromaVK + PRISM K2** Vulkan/gaming stack, lossless **Visor** dual-boot, and a universal bare-metal portability layer for openFyde / ARM64 images.

## Highlights

- **ChromaOS 45 (`OS`)**: Standalone Fedora 45 `aarch64` distribution with GPU-accelerated QtQuick / Wayland OOBE (`chromaos-firstboot`), KDE Plasma 6 / GNOME Wayland, `dnf5`, and GPG-signed package updates from [`repo.code002.xyz`](https://repo.code002.xyz).
- **Mesa ChromaVK `27.0.7` (`Mesa-Chromaos`)**: Open-source Adreno 830 Vulkan 1.4 driver (`drm/msm`, 270+ device extensions) featuring **DXR 1.2 Ray Tracing**, native AQE **Mesh Shader**, **Device Generated Commands**, A8xx `HYBRID_Z` FlexRender, **RustiCL OpenCL 3.1**, and built-in **`VK_CHROMA_prism`** (`prism_conv_v7` + `576×320` smart grid, dual-depth anti-disocclusion, 3×3 foreground MV dilation, adaptive history weighting, auto-reactive translucency mask, native Alpha UI overlay, and zero-reset DRS).
- **PRISM K2.5 Temporal-SR & PRISM-FG K2 Neural 2×/3×/4× MFG (`Prism`)**: Open-source GPL-3.0 temporal SR ([**Prism K2.5 Temporal-SR**](https://huggingface.co/mycode002/Prism-K2.5-Temporal-SR), `PRSN v8`, 368K FP16) and dual-mode neural multi-frame generation ([**PRISM-FG K2**](https://huggingface.co/mycode002/Prism-FG-K2), `PRFG v1`, 231K FP16, `1.65–1.95 ms` on Adreno 830), alongside [**Prism K2 Flash-400K**](https://huggingface.co/mycode002/Prism-K2-Flash-400K) & [**Prism K2 Pro-600k**](https://huggingface.co/mycode002/Prism-K2-Pro-600K), Hexagon V79 HVX NPU daemon (`prismd`), Track B DX12 FidelityFX FG bridge (`chromaos-prism-ffx 1.1.0`), **Chroma Gaming** (`chromaos-gaming 1.4.2`), and **Chroma HUD** (`chromaos-hud 1.1.1`).
- **Lossless Visor Dual-Boot (`UEFI-ChromaOS` + `linux-chromaos`)**: Non-destructive `Mu-Silicium` UEFI + key `selector` + Visor boot menu preserving stock Android/HyperOS, paired with near-mainline **Linux `7.4.0-rc6`**, Qualcomm Iris V4L2 M2M VA-API (`chromaos-vaapi-iris`), and ADSP Sensor Core auto-rotation (`libssc`).
- **Universal Portability & KVM-Free Container (`build` / `ChromaOS` / `cros-container`)**: Modular multi-device bring-up layer with shared `firmware` pools and a namespace Debian 13 container daemon with Vulkan & Xwayland passthrough.

## Architecture

```mermaid
flowchart LR
  Distro["OS (ChromaOS 45 / Fedora 45 RPMs)"] --> Repo["repo.code002.xyz (GPG-signed DNF)"]
  Mesa["Mesa-Chromaos (ChromaVK 27.0 / DXR 1.2 / VK_CHROMA_prism)"] --> Distro
  Prism["Prism + Hugging Face K2 Weights (Flash-400K / Pro-600k)"] --> Mesa
  Kernel["linux-chromaos (Linux 7.4-rc6 + SM8750 DTS)"] --> Distro
  FW["firmware (common / wlan / soc / board)"] --> Distro
  UEFI["UEFI-ChromaOS (Mu-Silicium + Visor)"] --> Boot["Lossless Dual-Boot (ESP + Loopback / GPT)"]
  Distro --> Boot
  Build["build + ChromaOS + cros-container"] --> Boot
```

## Open-Source Repositories & Models

| Repository / Resource | Stack | Purpose |
| :--- | :--- | :--- |
| [`OS`](https://github.com/Project-ChromaOS/OS) | Fedora 45 / RPM | Standalone ChromaOS 45 `aarch64` distro, OOBE releases, `chromaos-prism`, `chromaos-gaming`, `chromaos-hud`, `chromaos-vaapi-iris` |
| [`Mesa-Chromaos`](https://github.com/Project-ChromaOS/Mesa-Chromaos) | Mesa 27.0 / Vulkan 1.4 | ChromaVK Adreno 830 driver (`27.0.7`), DXR 1.2, Mesh Shader, RustiCL, and `VK_CHROMA_prism` (`540p→1080p` in `5.75 ms` / `3.26 ms @ INT=2`) |
| [`Prism`](https://github.com/Project-ChromaOS/Prism) | C / Hexagon HVX | `VK_CHROMA_prism` header, Hexagon V79 NPU daemon (`prismd`), and Adreno 830 smoke tests |
| [**Prism K2.5 Temporal-SR**](https://huggingface.co/mycode002/Prism-K2.5-Temporal-SR) | FP16 / PRSN v8 (GPL-3.0) | Default temporal neural SR (368K, 0.70 MB, 12ch lossless 2×2 HR-subpixel history, `+1.29 / +0.85 dB vs CR5`) |
| [**PRISM-FG K2**](https://huggingface.co/mycode002/Prism-FG-K2) | FP16 / PRFG v1 (GPL-3.0) | Dual-Mode 2×/3×/4× neural MFG (231K, 0.44 MB, 9L FlowHead + 11L SynthHead, `+5.03 dB` Track B / `1.65–1.95 ms`) |
| [**Prism K2 Flash-400K**](https://huggingface.co/mycode002/Prism-K2-Flash-400K) | FP16 / PRSN v7 (GPL-3.0) | Single-frame high-FPS True 2×2 Sub-Pixel HR neural SR weights (367K, 0.70 MB, 4.85× lower FLOPs) |
| [**Prism K2 Pro-600k**](https://huggingface.co/mycode002/Prism-K2-Pro-600K) | FP16 / PRSN v6 (GPL-3.0) | Flagship-quality single-frame True 2×2 Sub-Pixel HR neural SR weights (593K, 1.13 MB) |
| [`linux-chromaos`](https://github.com/Project-ChromaOS/linux-chromaos) | Linux `7.4-rc6` | Near-mainline ARM64 kernel tree, SM8750 / `piano` DTS, and layered `.config` fragments |
| [`UEFI-ChromaOS`](https://github.com/Project-ChromaOS/UEFI-ChromaOS) | EDK2 / Visor | Non-destructive `Mu-Silicium` UEFI + key `selector` + Visor dual-boot manager |
| [`device_xiaomi`](https://github.com/Project-ChromaOS/device_xiaomi) | Device BSP | Xiaomi device trees — reference bring-up for **Xiaomi Pad 8 Pro (`piano/`)**, `piano-touchd`, `piano-perfd`, ALSA UCM2 |
| [`device_samsung`](https://github.com/Project-ChromaOS/device_samsung) | Device BSP | Samsung device trees (`<codename>/`, ready for community PRs such as `gts7fewifi/`) |
| [`firmware`](https://github.com/Project-ChromaOS/firmware) | YAML / Python | Deduplicated shared wireless, SoC, and board `/lib/firmware` repository |
| [`build`](https://github.com/Project-ChromaOS/build) & [`ChromaOS`](https://github.com/Project-ChromaOS/ChromaOS) | Bash / Python / C | Multi-device portability builder, static `initramfs`, and runtime ELF/ARC++ patchers |
| [`cros-container`](https://github.com/Project-ChromaOS/cros-container) | Python / Shell | KVM-free `pivot_root` Debian 13 Linux container daemon with Vulkan & `xwayland-run` |
| [`docs`](https://github.com/Project-ChromaOS/docs) & [`website`](https://github.com/Project-ChromaOS/website) | VitePress / Vue 3 | Bilingual handbook ([EN](https://github.com/Project-ChromaOS/docs/blob/main/README.md) / [简体中文](https://github.com/Project-ChromaOS/docs/blob/main/zh-CN/README.md)) and official site ([`code002.xyz`](https://code002.xyz)) |

## Quick Start & Online Updates

- **Update an existing ChromaOS 45 install** (pulls signed **Mesa ChromaVK `27.0.7`**, **Prism K2.5 Temporal-SR + PRISM-FG K2**, **prism-ffx `1.1.0`**, and **Chroma Gaming `1.4.2`**):

```bash
sudo dnf upgrade --refresh
```

- **Build ChromaOS 45 from source**:

```bash
git clone https://github.com/Project-ChromaOS/OS.git && cd OS
./build.sh BOARD=xiaomi-piano DESKTOP=kde TASK=validate
./build.sh BOARD=xiaomi-piano TASK=rpm
sudo ./build.sh BOARD=xiaomi-piano DESKTOP=kde TASK=rootfs
```

## Reference Hardware — Xiaomi Pad 8 Pro (`piano` / `sm8750`)

- **Compute & GPU**: Snapdragon 8 Elite (`sm8750`), Adreno 830 via open-source `drm/msm` + **ChromaVK `27.0.7`** (`vkmark 25,134`, `FurMark 2.11 1080p 2,566 pts / 42.8 FPS` with `HYBRID_Z`)
- **PRISM K2.5 Silicon Performance (`1100 MHz`, `540p → 1080p`)**: **Prism K2.5 Temporal-SR** (`PRSN v8`) + **PRISM-FG K2** (`PRFG v1`) run in **`5.75 ms` full (`3.26 ms/frame` @ `INTERVAL=2`, `P99 5.85 ms`, `4.93 W`)**, `2×` FG `1.73 ms` (`6.41 W`), `3×` FG `1.57 ms/sub` (`6.19 W`), `4×` FG `1.56 ms/sub` (`7.54 W`); on 88 strictly unseen AAA frames (`2.0×`) PRISM K2.5 achieves **`34.617 dB` (`+0.965 dB` vs AMD FSR 4.1.2 3f `33.652 dB`, `+1.526 dB` vs FSR 3.1-TSR `33.091 dB`)**, verified drift-free across 300 continuous recursive 1080p frames (`RGB bias 0.04–0.13 / 255`)
- **Display, Media & Peripherals**: Novatek NT36532 dual-DSI (`3200×2136` @ 144 Hz) + `piano-touchd`, Qualcomm Iris VPU35 VA-API, WCN7860 Wi-Fi 7 / BT, ADSP 4× FS19xx UCM2, ADSP Sensor Core (`libssc`), and Nanosic WN8030 keyboard/pen dock

## Sponsors

Special thanks to [**Jtti**](https://www.jtti.cc) for generously sponsoring the Hong Kong cloud server infrastructure powering Project ChromaOS's signed RPM/DNF package mirror ([`repo.code002.xyz`](https://repo.code002.xyz)), official website ([`code002.xyz`](https://code002.xyz)), and MediaWiki.

## Community

- **Website (官网)**: [https://code002.xyz](https://code002.xyz)
- **Devices Wiki (设备总表)**: [https://code002.xyz/wiki/index.php/Devices](https://code002.xyz/wiki/index.php/Devices)
- **DNF Mirror (软件源)**: [https://repo.code002.xyz](https://repo.code002.xyz)
- **QQ Group (交流群)**: `1092274657`
