# Contributing to Project ChromaOS

Thank you for helping make bare-metal FydeOS and mainline Linux more portable across ARM64 hardware!

## Architecture Rules

1. **Keep `ChromaOS` core hardware-agnostic.** Never hardcode board-specific DTBs, GIDs, `/dev` nodes, or panel timings inside `ChromaOS/initramfs/init.c`, `ChromaOS/common/`, or `cros-container`. Declare hardware differences in `device.yaml`, `soc/<gpu_profile>/`, or `device_<vendor>/<codename>/rootfs-overlay/`.
2. **Never commit proprietary patched binaries.** Runtime binary adaptations belong in `ChromaOS/common/patchers.py` so every user can verify and regenerate images from an unmodified official VMware image.
3. **Preserve UNIX symlinks & modes.** If working from Windows + WSL2 on a shared drive, always stage and commit repositories (`ChromaOS`, `cros-container`, `device_*`) inside Linux/WSL2 so `120000` symlinks and executable permissions (`0755`, `4755`) stay intact.

## Adding a New Device (`device_<vendor>/<codename>`)

Project ChromaOS uses **per-vendor device repositories** named `device_<vendor>` (for example, [`device_xiaomi`](https://github.com/Project-ChromaOS/device_xiaomi) and [`device_samsung`](https://github.com/Project-ChromaOS/device_samsung)), where each device model lives in its own `<codename>/` subdirectory (e.g., `device_xiaomi/piano/`, `device_samsung/gts7fewifi/`).

1. Start from the checklist in [`ChromaOS/docs/PORTING_GUIDE.md`](https://github.com/Project-ChromaOS/ChromaOS/blob/main/docs/PORTING_GUIDE.md).
2. Scaffold the board directory under `device_<vendor>/<codename>/`:
   ```bash
   python3 ChromaOS/tools/new-device.py --vendor <vendor> --codename <codename> --soc <soc>
   ```
3. Write a clean `device.yaml` referencing an existing SoC profile (`qcom-adreno`, `generic-drm`, or a new shared profile under `ChromaOS/soc/`).
4. Include only device-specific ALSA UCM/UCM2 files, udev rules, and Upstart services in `rootfs-overlay/` — omit stock upstream configs already present in the VMware base image.
5. Validate locally before opening a PR:
   ```bash
   python3 ChromaOS/tools/validate-device.py --device ./device_<vendor>/<codename> --strict-files
   ```
6. Open a Pull Request to `Project-ChromaOS/device_<vendor>` adding `<codename>/` (or open a **New Device Port** issue if `Project-ChromaOS/device_<vendor>` does not exist yet so maintainers can create it).
7. Register `boards/<vendor>-<codename>.yaml` in [`Project-ChromaOS/build`](https://github.com/Project-ChromaOS/build) with `device_repo.dir: device_<vendor>` and `device_repo.subdir: <codename>`.

## Running Tests Locally

- **ChromaOS**:
  ```bash
  cd ChromaOS
  bash initramfs/build_initrd.sh /tmp/initrd-test.img
  python3 -m unittest discover -s tests -v
  ```
- **cros-container**:
  ```bash
  cd cros-container
  python3 -m unittest discover -s tests -v
  bash -n install.sh && sh -n guest/xwayland-run
  ```
