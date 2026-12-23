# ThinkPad T14s Gen 2 (Intel i5-1145G7) OpenCore EFI [WIP]

Work-in-progress OpenCore EFI for **Lenovo ThinkPad T14s Gen 2 (Intel)**, adapted from `BrunoBBS/thinkpad-T14-Gen2-hackintosh` and matched against real hardware IDs dumped on Arch Linux.

> **Disclaimer:** Not yet boot-tested end-to-end. SMBIOS identifiers (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) are replaced with placeholders. Generate your own with `macserial` before booting.

## Tested Hardware (from `lspci -nn` / ALSA codec dump)

| Component | Model / Hardware ID | Notes |
| --- | --- | --- |
| CPU | Intel Core i5-1145G7 (Tiger Lake-U) | SMBIOS: `MacBookPro16,2` |
| iGPU | Intel Iris Xe Graphics GT2 (`8086:9a49`, rev 01) | Uses `WhateverXe.kext` (`WhateverGreen.kext` disabled) |
| Audio | Intel 500 Series HD Audio (`8086:a0c8`) / Realtek ALC257 (`0x10ec0257`) | Uses `AppleALC.kext` + `IntelSSTDMIC.kext` |
| Ethernet | Intel I219-LM (`8086:15fb`, rev 20) | Uses `IntelMausi.kext` |
| Wi-Fi / BT | Intel Wi-Fi 6E AX210 (`8086:2725`, rev 1a) | Uses `ForbiddenItlwm.kext` + Intel BT kexts (needs boot test on AX210) |
| NVMe | Samsung SM981 / PM981 / PM983 (`144d:a808`) | Includes `NVMeFix.kext` (watch for IONVMeFamily panics) |

## Changes from T14 Gen 2 Reference

- Removed `SSDT-PS2K-ABNT2.aml` (ABNT2 keyboard layout remap)
- Removed `SSDT-dGPU-Off.aml` (no discrete GPU present on this unit)
- Removed `SSDT-SDCard-Off.aml` (card reader layout differs from T14 Gen 2)
- Enabled `-v` and debug logging (`AppleDebug=True`, `ApplePanic=True`, `Target=67`)
- Sanitized `PlatformInfo -> Generic` serial values

## Pending / TODO

- First verbose boot test & log collection
- Verify AX210 (`8086:2725`) Wi-Fi / Bluetooth behavior
- Verify Samsung `144d:a808` NVMe stability
- Rebuild `USBMap.kext` specifically for T14s Gen 2 ports
