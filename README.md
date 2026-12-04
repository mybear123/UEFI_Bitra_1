# UEFI firmware for the realme GT Neo2 (`bitra`)

Board firmware for **realme GT Neo2** (`bitra`, `RMX3370` / `RE5473` / `RE879AL1`),
SoC **SM8250-AC** (Snapdragon 870), built for the UniXNU port of iOS 16.5.

This repository is a **board-owned firmware tree**, not a fork of Mu-Silicium: it carries one
imported snapshot of the upstream tree we build with, and then only commits that describe this
board. That keeps the history small and the diff readable; the upstream project and its history
stay where they belong.

## Provenance

| Piece | Source | Pin |
| --- | --- | --- |
| Mu-Silicium tree | [Project-Silicium/Mu-Silicium](https://github.com/Project-Silicium/Mu-Silicium) | `v4.1-30` (imported at `27c8ff61`, the last commit of the previous firmware tree) |
| `UniXNUPkg`, `DarwinBootPkg` | [UniXNU/UniXNU](https://github.com/UniXNU/UniXNU) | `bd22fb3` (`package/UniXNUPkg`, `drivers/DarwinBoot/DarwinBootPkg`) |
| `Binaries/bitra` | [Project-Silicium/Device-Binaries](https://github.com/Project-Silicium/Device-Binaries) | imported snapshot |
| `Silicium-ACPI` | [Project-Silicium/Silicium-ACPI](https://github.com/Project-Silicium/Silicium-ACPI) | imported files, no submodule |

The board package is `Platforms/Realme/bitraPkg`, the build description is
`Resources/Configs/bitra.toml`, and the device tree is `Resources/DTBs/bitra.dtb`.

The device-side record (kernel configuration, storage, boot chain, evidence) lives in
[mybear123/UniXNU_Bitra_realme_GT_Neo2](https://github.com/mybear123/UniXNU_Bitra_realme_GT_Neo2).

## What this tree changes against upstream

- `Platforms/Realme/bitraPkg` — the board platform, its DSC/FDF, memory map and UEFI defines
  (`ENABLE_SECUREBOOT 0`, `DEVICE_MODEL 2`, `SHIP_MODE FALSE`).
- `UniXNUPkg`, `DarwinBootPkg` — the UniXNU firmware side is checked in at this tree's root and
  reached through `PackagesPath`; no external UniXNU checkout is needed to build the firmware.
- `Binaries/bitra` only. The other vendors' prebuilt blobs are not carried; this tree builds
  `bitra` alone.
- `Resources/MuPatches` and `Resources/Configs/bitra.toml` as the board needs them.

## Build

```sh
bash ./setup_env.sh -p apt          # Debian/Ubuntu host, one time
./build_uefi.py -d bitra -r DEBUG -c
```

Output: `Build/bitraPkg/DEBUG_CLANGPDB/FV/SILICIUM_UEFI.fd` (must be exactly 3,145,728 bytes;
the FD window is `0x9FC00000 + 0x300000`).

With a UniXNU checkout, the same build is driven by the device repository:

```sh
./unixnu build firmware -D ../UniXNU-bitra --uefi ../UEFI_Bitra_1
```

The CLANGPDB backend needs a matched LLVM: an Apple clang 24 with the system `llvm-lib` 18
fails with `Unknown attribute kind (102)`. Put an LLVM 18 toolchain first on `PATH`.

`CI` builds the same target on every push; see `.github/workflows/bitra.yml`.

## Flashing

The FD is packed into an Android boot image by the device repository's `unixnu bootimg`
together with `BootShim` and `Resources/DTBs/bitra.dtb`. Flash that image, not the FD alone:

```sh
fastboot flash boot boot.img
fastboot reboot
```

The boot partition is 96 MiB on this board, so every image must stay below that.

## Credits

- [Project Silicium](https://github.com/Project-Silicium) for Mu-Silicium and the `bitraPkg`
  platform this board is built from.
- [Microsoft](https://github.com/microsoft/) for [Project Mu](https://microsoft.github.io/mu/),
  which powers the firmware.
- [WOA-Project](https://github.com/WOA-Project/) and [Project Aloha](https://github.com/Project-Aloha/)
  for the platform bases some of this code descends from.
- The UniXNU project for `UniXNUPkg` and `DarwinBootPkg`.

## License

BSD-2-Clause-Patent, as upstream. GPL drivers, if any, keep their own license.