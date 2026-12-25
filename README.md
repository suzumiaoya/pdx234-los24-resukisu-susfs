# Sony Xperia 1 V (`pdx234`) — LineageOS 24.0 (Android 17) Kernel (ReSukiSU + SUSFS)

Automated cloud-compiled custom kernel for **Sony Xperia 1 V (`pdx234`)** running **LineageOS 24.0 (Android 17)**, automatically synced to official LineageOS `pdx234` weekly builds (`LineageOS/android_kernel_sony_sm8550` + live extracted `IKCONFIG` + exact Boot Header v4 metadata).

## Features
- **ReSukiSU v4.1.0** (pinned commit `a13d71f6`, matched with `ReSukiSU v4.1.0` Manager APKs)
- **SUSFS v2.1.0** (pinned commit `e4bd49f7`, bundled with `sidex15/susfs4ksu-module` `v1.5.2+_R28` which supports SUSFS v2.1.0)
- **Full LTO + Strict CFI** (`CONFIG_LTO_CLANG_FULL=y` + `CONFIG_CFI_CLANG=y`, mandatory for stock `vendor_dlkm` compatibility; `KPM` disabled by default for stability)
- **Baseband-guard LSM** (pinned commit `48d9fdea`, modem/baseband partition protection)
- **LZ4 1.10.0 + LZ4KD ZRAM** & **TCP BBR**
- Outputs both **AnyKernel3 zip** and a ready-to-flash **Boot Header v4 `boot.img`** (with `os_version` / security patch level auto-matched to the official LineageOS `boot.img`)

## Automated Cloud Sync & Build
- Scheduled every **Sunday & Wednesday at 12:00 UTC (20:00 CST)** — right after LineageOS publishes weekly `pdx234` builds.
- Automatically queries the LineageOS Downloads API (`build-manifest.xml` + `boot.img`) to detect changes in kernel commit, boot header security patch level, official `IKCONFIG`, or pinned KSU/SUSFS/Clang versions.
- Skips rebuilding in ~15–25s when an identical complete release already exists; otherwise builds with hard pre-compile and post-build safety gates (directly verifying embedded `IKCONFIG`, Full LTO, CFI, KSU/SUSFS, `AnyKernel3` zip, and Boot Header v4) and atomically publishes to **Latest Release** (non-default manual variants use distinct tags and never overwrite the canonical `Latest` release).

## Flashing
1. Ensure your phone's active/target slot matches the LineageOS 24.0 build date in the Release title (do **not** mix kernel minor versions such as `5.15.211` vs `5.15.223`).
2. Flash `boot-pdx234-los24-resukisu-susfs.img` via fastboot:
   ```bash
   fastboot flash boot_a boot-pdx234-los24-resukisu-susfs.img  # or boot_b / boot
   fastboot reboot
   ```
   *(Or flash `AnyKernel3-pdx234-los24-resukisu-susfs.zip` from an already-rooted kernel flasher.)*

## Credits
Adapted from `spacealtctrl/a16_sony_sm8550_SukiSU_SUSFS` for LineageOS 24.0 (`lineage-24.0`), with upstream thanks to LineageOS, ReSukiSU, simonpunk (SUSFS), ShirkNeko, vc-teahouse (Baseband-guard), zzh20188, sidex15, and WildKernels.
