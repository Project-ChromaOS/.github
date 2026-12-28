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
  <a href="https://github.com/Project-ChromaOS/Mesa-Chromaos"><img src="https://img.shields.io/badge/ChromaVK-27.0.0--34%20%7C%20Vulkan%201.4-f59e0b?style=flat-square" alt="ChromaVK 27.0.0-34" /></a>
  <a href="https://huggingface.co/mycode002/Prism-K2-Flash-400K"><img src="https://img.shields.io/badge/PRISM%20K2-Flash--400K%20%2F%20Pro--600k-ff8c2a?style=flat-square" alt="PRISM K2 Weights" /></a>
  <a href="https://code002.xyz"><img src="https://img.shields.io/badge/Website-code002.xyz-38bdf8?style=flat-square" alt="Website" /></a>
  <a href="https://code002.xyz/wiki/index.php/Devices"><img src="https://img.shields.io/badge/Devices-Wiki-6366f1?style=flat-square" alt="Devices Wiki" /></a>
  <a href="https://repo.code002.xyz"><img src="https://img.shields.io/badge/Mirror-repo.code002.xyz-0ea5e9?style=flat-square" alt="DNF Mirror" /></a>
  <a href="https://github.com/Project-ChromaOS/.github/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-blue?style=flat-square" alt="License: GPL-3.0" /></a>
  <img src="https://img.shields.io/badge/QQ%20Group-1092274657-12B7F5?style=flat-square" alt="QQ Group 1092274657" />
</p>

**Project ChromaOS** brings native desktop Linux to modern Snapdragon / ARM64 tablets and phones without proprietary downstream `kgsl-3d0` blobs — combining a standalone **ChromaOS 45 (Fedora 45 `aarch64`)** distribution with GPG-signed DNF updates, our open-source **Mesa ChromaVK + PRISM K2** Vulkan/gaming stack, lossless **Visor** dual-boot, and a universal bare-metal portability layer for openFyde / ARM64 images.

## Highlights

- **ChromaOS 45 (`OS`)**: Standalone Fedora 45 `aarch64` distribution with GPU-accelerated QtQuick / Wayland OOBE (`chromaos-firstboot`), KDE Plasma 6 / GNOME Wayland, `dnf5`, and GPG-signed package updates from [`repo.code002.xyz`](https://repo.code002.xyz).
- **Mesa ChromaVK `27.0.0-34` (`Mesa-Chromaos`)**: Open-source Adreno 830 Vulkan 1.4 driver (`drm/msm`, 270+ device extensions) featuring **DXR 1.2 Ray Tracing**, native AQE **Mesh Shader**, **Device Generated Commands**, A8xx `HYBRID_Z` FlexRender, **RustiCL OpenCL 3.1**, and built-in **`VK_CHROMA_prism`**.
- **PRISM K2 Neural Super-Resolution & Track B 2×–4× Frame Generation (`Prism`)**: Open-source GPL-3.0 **True 2×2 Sub-Pixel HR** neural SR weights ([**Prism K2 Flash-400K**](https://huggingface.co/mycode002/Prism-K2-Flash-400K) & [**Prism K2 Pro-600k**](https://huggingface.co/mycode002/Prism-K2-Pro-600K)), Hexagon V79 HVX NPU daemon (`prismd`), Track B DX12 FidelityFX FG bridge (`chromaos-prism-ffx`), **Chroma Gaming** control panel (`chromaos-gaming`), and **Chroma HUD** (`chromaos-hud`).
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
| [`Mesa-Chromaos`](https://github.com/Project-ChromaOS/Mesa-Chromaos) | Mesa 27.0 / Vulkan 1.4 | ChromaVK Adreno 830 driver (`27.0.0-34`), DXR 1.2, Mesh Shader, RustiCL, and `VK_CHROMA_prism` (PRSN v6/v7 + Track B FG) |
| [`Prism`](https://github.com/Project-ChromaOS/Prism) | C / Hexagon HVX | `VK_CHROMA_prism` header, Hexagon V79 NPU daemon (`prismd`), and Adreno 830 smoke tests |
| [**Prism K2 Flash-400K**](https://huggingface.co/mycode002/Prism-K2-Flash-400K) | FP16 / PRSN v7 (GPL-3.0) | Default high-FPS True 2×2 Sub-Pixel HR neural SR weights (367K, 0.70 MB, 4.85× lower FLOPs) |
| [**Prism K2 Pro-600k**](https://huggingface.co/mycode002/Prism-K2-Pro-600K) | FP16 / PRSN v6 (GPL-3.0) | Flagship-quality True 2×2 Sub-Pixel HR neural SR weights (593K, 1.13 MB) |
| [`linux-chromaos`](https://github.com/Project-ChromaOS/linux-chromaos) | Linux `7.4-rc6` | Near-mainline ARM64 kernel tree, SM8750 / `piano` DTS, and layered `.config` fragments |
| [`UEFI-ChromaOS`](https://github.com/Project-ChromaOS/UEFI-ChromaOS) | EDK2 / Visor | Non-destructive `Mu-Silicium` UEFI + key `selector` + Visor dual-boot manager |
| [`device_xiaomi`](https://github.com/Project-ChromaOS/device_xiaomi) | Device BSP | Xiaomi device trees — reference bring-up for **Xiaomi Pad 8 Pro (`piano/`)**, `piano-touchd`, `piano-perfd`, ALSA UCM2 |
| [`device_samsung`](https://github.com/Project-ChromaOS/device_samsung) | Device BSP | Samsung device trees (`<codename>/`, ready for community PRs such as `gts7fewifi/`) |
| [`firmware`](https://github.com/Project-ChromaOS/firmware) | YAML / Python | Deduplicated shared wireless, SoC, and board `/lib/firmware` repository |
| [`build`](https://github.com/Project-ChromaOS/build) & [`ChromaOS`](https://github.com/Project-ChromaOS/ChromaOS) | Bash / Python / C | Multi-device portability builder, static `initramfs`, and runtime ELF/ARC++ patchers |
| [`cros-container`](https://github.com/Project-ChromaOS/cros-container) | Python / Shell | KVM-free `pivot_root` Debian 13 Linux container daemon with Vulkan & `xwayland-run` |
| [`docs`](https://github.com/Project-ChromaOS/docs) & [`website`](https://github.com/Project-ChromaOS/website) | VitePress / Vue 3 | Bilingual handbook ([EN](https://github.com/Project-ChromaOS/docs/blob/main/README.md) / [简体中文](https://github.com/Project-ChromaOS/docs/blob/main/zh-CN/README.md)) and official site ([`code002.xyz`](https://code002.xyz)) |

## Quick Start & Online Updates

- **Update an existing ChromaOS 45 install** (pulls signed **Mesa ChromaVK `27.0.0-34`**, **Prism K2 Flash-400K / Pro-600k**, and **Chroma Gaming**):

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

- **Compute & GPU**: Snapdragon 8 Elite (`sm8750`), Adreno 830 via open-source `drm/msm` + **ChromaVK `27.0.0-34`** (`vkmark 25,134`, `FurMark 2.11 1080p 2,566 pts / 42.8 FPS` with `HYBRID_Z`)
- **PRISM K2 Silicon Performance (`1100 MHz`)**: **Prism K2 Flash-400K** runs in **`6.74 ms`** (`360p→900p`) / **`10.36 ms`** (`480p→1080p`) — **`3.37 / 5.18 ms/frame`** amortized at `INTERVAL=2` — with 8-unseen-AAA zero-shot `+1.140 dB` (`1.5×`) / `+0.565 dB` (`2.0×`) and CJK/EN HUD `+1.430 / +0.743 dB vs CR5`; **Cyberpunk 2077 / Resident Evil 9 / Stellar Blade** run locally at `37.9–43.5` native FPS → **`75–90+ FPS`** with Track B 2× FG
- **Display, Media & Peripherals**: Novatek NT36532 dual-DSI (`3200×2136` @ 144 Hz) + `piano-touchd`, Qualcomm Iris VPU35 VA-API, WCN7860 Wi-Fi 7 / BT, ADSP 4× FS19xx UCM2, ADSP Sensor Core (`libssc`), and Nanosic WN8030 keyboard/pen dock

## Sponsors

Special thanks to [**Jtti**](https://www.jtti.cc) for generously sponsoring the Hong Kong cloud server infrastructure powering Project ChromaOS's signed RPM/DNF package mirror ([`repo.code002.xyz`](https://repo.code002.xyz)), official website ([`code002.xyz`](https://code002.xyz)), and MediaWiki.

## Community

- **Website (官网)**: [https://code002.xyz](https://code002.xyz)
- **Devices Wiki (设备总表)**: [https://code002.xyz/wiki/index.php/Devices](https://code002.xyz/wiki/index.php/Devices)
- **DNF Mirror (软件源)**: [https://repo.code002.xyz](https://repo.code002.xyz)
- **QQ Group (交流群)**: `1092274657`
