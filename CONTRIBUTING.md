# Contributing to Project ChromaOS

Thank you for helping make bare-metal FydeOS and mainline Linux more portable across ARM64 hardware!

## Architecture Rules

1. **Keep `ChromaOS` core hardware-agnostic.** Never hardcode board-specific DTBs, GIDs, `/dev` nodes, or panel timings inside `ChromaOS/initramfs/init.c`, `ChromaOS/common/`, or `cros-container`. Declare hardware differences in `device.yaml`, `soc/<gpu_profile>/`, or `device-<vendor>-<codename>/rootfs-overlay/`.
2. **Never commit proprietary patched binaries.** Runtime binary adaptations belong in `ChromaOS/common/patchers.py` so every user can verify and regenerate images from an unmodified official VMware image.
3. **Preserve UNIX symlinks & modes.** If working from Windows + WSL2 on a shared drive, always stage and commit repositories (`ChromaOS`, `cros-container`, `device-*`) inside Linux/WSL2 so `120000` symlinks and executable permissions (`0755`, `4755`) stay intact.

## Adding a New Device (`device-<vendor>-<codename>`)

1. Start from the checklist in [`ChromaOS/docs/PORTING_GUIDE.md`](https://github.com/Project-ChromaOS/ChromaOS/blob/main/docs/PORTING_GUIDE.md).
2. Write a clean `device.yaml` referencing an existing SoC profile (`qcom-adreno`, `generic-drm`, or a new shared profile under `ChromaOS/soc/`).
3. Include only device-specific ALSA UCM/UCM2 files, udev rules, and Upstart services in `rootfs-overlay/` — omit stock upstream configs already present in the VMware base image.
4. Validate locally before opening a PR or requesting an org repo:
   ```bash
   python3 ChromaOS/tools/validate-device.py --device ./device-<vendor>-<codename> --strict-files
   ```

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
