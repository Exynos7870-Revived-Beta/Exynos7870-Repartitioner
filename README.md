# Exynos 7870 Safe Repartitioner

A pure-shell, Android 12.1+ compatible GPT repartitioner flashable zip for all **19 Samsung Exynos 7870** phones and tablets under `Exynos7870-Revived-Beta`.

Inspired by Astrako's original `universal7870_repartitioner_V1.0` (Apache-2.0), rewritten from scratch to fix Android 12.1 compatibility and GPT safety issues.

> **Warning:** Repartitioning modifies `/dev/block/mmcblk0` and **erases all data on `SYSTEM`, `VENDOR`, `CACHE`, `ODM`, and `USERDATA`**. Back up your data and EFS before flashing.

## Supported Devices (19)

| Codename | Bootloader Prefix |
| --- | --- |
| `a2corelte` | `A260` |
| `a3xpremiumlte` | `A310` |
| `a3y17lte` | `A320` |
| `a6lte` | `A600` |
| `gtactive2lte` | `T395` |
| `gtanotexllte` | `P585` |
| `gtanotexlwifi` | `P580` |
| `gtaxladwifi` | `T583` |
| `gtaxllte` | `T585` |
| `gtaxlwifi` | `T580` |
| `j5y17lte` | `J530` |
| `j6lte` | `J600` |
| `j7toplte` | `J737` |
| `j7velte` | `J701` |
| `j7xelte` | `J710` |
| `j7y17lte` | `J730` |
| `m10lte` | `M105` |
| `on7xelte` | `G610` |
| `on7xreflte` | `G611` |

## Default Layout

| Partition | Default Size | Notes |
| --- | --- | --- |
| `SYSTEM` | `4096 MiB` (`3072 MiB` on `<10 GiB` eMMC) | 1 MiB aligned |
| `VENDOR` | `512 MiB` | Created if missing |
| `CACHE` | `64 MiB` | 1 MiB aligned |
| `ODM` | `128 MiB` | Only if `ODM` exists after `SYSTEM` |
| `OMR` / `CP_DEBUG` / `NAD_FW` / `NAD_REFER` | Exact original sector count | Preserved with no rounding |
| `HIDDEN` | Dropped (`DROP_HIDDEN=1`) | Configurable |
| `USERDATA` | All remaining space | Requires `>= 1024 MiB` free |

## Safety Features

- **Uses recovery's own `sgdisk`** (`#!/sbin/sh`, writes UI output via `/proc/self/fd/$OUTFD` for Android `mksh` compatibility with multi-digit file descriptors) — no bundled Android 28 `/sbin/linker64` binary or 32-bit Edify updater.
- **Exact-column GPT parsing** and integer sector math (no substring `grep` or fractional MiB truncation).
- **Pre-flight checks**: verifies `/dev/block/platform/13540000.dwmmc0`, supported device, critical partitions (`BOOT`, `RECOVERY`, `EFS`, `RADIO`, `CPEFS`, `PARAM`, `BL1`, `BL2`) strictly before `SYSTEM`, no unknown partitions after `SYSTEM`, and sufficient space for `USERDATA`.
- **Backup & rollback**: runs `sgdisk --backup` to `/tmp` (plus `/external_sd`, `/sdcard1`, `/sdcard` if mounted), applies all changes in a **single** `sgdisk` call preserving partition numbers, runs `sgdisk --verify`, and automatically restores the backup if write or verify fails.
- **Safe `ODM` format**: formats `ODM` only if `ODM` exists in the new layout.

## Optional `repart.conf`

Place a `repart.conf` file next to the zip (or at `/sdcard/repart.conf` / `/tmp/repart.conf`) to override defaults without rebuilding. See [`repart.conf.example`](repart.conf.example).

```ini
SYSTEM_MIB=4096
VENDOR_MIB=512
CACHE_MIB=64
ODM_MIB=128
DROP_HIDDEN=1
MIN_DATA_MIB=1024
DRY_RUN=1
```

Set `DRY_RUN=1` first to print the exact planned GPT layout and `sgdisk` command without modifying the disk.

## Usage

1. Boot into TWRP / OrangeFox / PBRP 12.1 (or legacy TWRP 3.x).
2. Flash `Exynos7870_Safe_Repartitioner_v2.0.2.zip` (optionally with `repart.conf` set to `DRY_RUN=1` first).
3. Wait for automatic reboot back into recovery.
4. Wipe **System**, **Vendor**, **Cache**, and **Format Data** before installing your ROM.

## Restoring a Stock Layout

Either restore the saved GPT backup (`sgdisk --load-backup=/external_sd/exynos7870_gpt_backup_*.bin /dev/block/mmcblk0`) or flash your device's stock firmware + PIT in Odin/Heimdall.

## Building the Zip

```bash
zip -r9 Exynos7870_Safe_Repartitioner_v2.0.2.zip META-INF/
```

Ensure `META-INF/com/google/android/update-binary` keeps executable permissions (`0755`).

## License

Licensed under the [Apache License 2.0](LICENSE).
