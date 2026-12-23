# ThinkPad T14s Gen 2 (Intel i5-1145G7) OpenCore EFI — macOS Sequoia 15.8.5

Config and notes for running macOS Sequoia 15.8.5 on the **Lenovo ThinkPad T14s Gen 2 (Intel)** with graphics acceleration (WhateverXe). Tested 2026-12; this is a personal setup shared for reference, not a polished release.

> **No binaries here.** No kexts, no OpenCore/EFI drivers. See [KEXTS.md](KEXTS.md) for the exact kext list and versions, and download them from their upstream projects.
> **SMBIOS is sanitized.** Generate your own `MLB`, `ROM`, `SystemSerialNumber`, `SystemUUID` (e.g. with `macserial`) before booting. Never reuse someone else's values.
> Use at your own risk. Back up your data. I'm not affiliated with any of the projects below.

## Hardware (as tested)

| | |
|---|---|
| Machine | ThinkPad T14s Gen 2 (Intel), 16 GB LPDDR4X |
| CPU / iGPU | Core i5-1145G7, Iris Xe `8086:9a49` rev 01 |
| Internal panel | **4K eDP**, 310x170 mm, DPCD rev 1.4 (see below) <!-- TODO: panel model if known --> |
| Wi-Fi / BT | Intel AX210 (`8086:2725`) |
| Audio | Realtek ALC257 (AppleALC, layout-id 11) |
| Touchpad | ELAN0676 (`04F3:3195`, I2C) |
| SSD (macOS installed on) | external USB SSD. Internal Samsung MZVLB512HBJQ (PM981a family) is **not** used for macOS (see Notes) |
| SMBIOS | `MacBookPro16,2` |

## Status (macOS 15.8.5)

Working:
- Internal 3840x2160 display with HiDPI, Metal 2, 30-bit framebuffer, 1536 MB VRAM
- Brightness (slider and Fn keys)
- Keyboard / TrackPoint (VoodooPS2), touchpad (VoodooI2C + VoodooI2CHID + `_OSI`→`XOSI`)
- Wi-Fi (ForbiddenItlwm, Sequoia build), speakers, webcam, battery info
- Sleep / wake (a one-hour sleep resumed to the lock screen; longer tests not done)
- External monitor through a USB-C hub (WQHD)

Not working / not verified:
- **Bluetooth (AX210)**: the controller does not show up on USB in macOS. Kexts load, but the USB device is not visible. Possibly a USB map issue; not investigated further.
- **HDMI port (direct)**: no output. Cause unknown; some Tiger Lake laptops wire HDMI to a Type-C DDI, which WhateverXe does not support (see WhateverXe issue #196). Not verified on this unit.
- **Internal microphone**: not working (not needed by me).
- AirDrop / Continuity: not tried.
- Tahoe: unaccelerated Tahoe was too slow to use; **Tahoe with WhateverXe 0.9.0 is untested**.
- An intermittent screen flicker was seen early on and then stopped; cause unconfirmed.

## Key finding: black screen with WhateverXe 0.8.7, fixed by 0.9.0

With WhateverXe **0.8.7** + WhateverXe-Graphics **0.4.6**, the system boots but both the internal panel and HDMI stay black (CapsLock LED and disk activity show the OS is alive). Disabling WhateverXe brings back the unaccelerated desktop.

The only intentional change between the black-screen and the working setup was replacing `WhateverXe.kext` **0.8.7 → 0.9.0** (config otherwise restored from the black-screen state). With 0.9.0 the panel lights up.

The internal panel is an eDP 1.4 sink with **MAX_LINK_RATE = 0** and an optional link-rate table. DPCD dump (read from Linux via `/dev/drm_dp_aux0`, offsets 0x000–0x01F):

```
14 00 c4 41 00 00 01 c0 02 00 00 00 00 0b 80 00
a4 1f 30 2a 76 2f bc 34 48 3f d4 49 60 54 78 69
```

Decoded: 4 lanes, rates 1.62 / 2.16 / 2.43 / 2.7 / 3.24 / 3.78 / 4.32 / 5.4 Gbps. The 0.9.0 release notes mention using the panel's link-rate table for the internal eDP on Tiger Lake, which fits this symptom. I did not collect WhateverXe logs, so the causal link is an inference, not proven.

## Notes

- **WhateverXe + AMFI**: the Graphics pkg needs `AMFIAnchor` + `AMFIAnchorInjector` and `csr-active-config = 03080000`. Do not enable WhateverGreen together with WhateverXe.
- **Graphics pkg**: install `WhateverXe-Graphics-0.4.6.pkg` from the installed macOS (it does not apply in the recovery). If the screen goes black, disable `WhateverXe.kext` in `config.plist` and boot again; no uninstall was needed.
- **Brightness**: the `SSDT-PNLF.aml` shipped with the base EFI did not work with WhateverXe on this unit. I replaced it with the one from BrunoBBS's T14 Gen 2 EFI (backlight device at `PC00.GFX0`, `_UID 0x13`).
- **Wi-Fi in recovery**: ForbiddenItlwm (Tahoe/Sequoia build) gave a working Wi-Fi menu in recovery. The Big Sur `AirportItlwm` from the base EFI must be disabled on newer macOS.
- **Bluetooth kexts**: `IntelBluetoothInjector` should stay disabled on Monterey+. `IntelBTPatcher` 2.5.0 is reported to panic on Sequoia, so it is disabled.
- `-no_compat_check` is unnecessary with `MacBookPro16,2` on Sequoia/Tahoe.
- **NVMe**: Samsung PM981-family SSDs are reported to cause kernel panics on macOS even with NVMeFix (see the Dortania Anti-Hackintosh Buyer's Guide). I run macOS from an external SSD. <!-- TODO: update if you install on the internal SSD -->
- Boot-args in this config: see `config.plist` (`NVRAM → Add → 7C436110-…-FE41995C9F82 → boot-args`). <!-- TODO: paste the final boot-args here -->

## Versions

OpenCore: <!-- TODO: version --> macOS: 15.8.5 (<!-- TODO: build number -->)
WhateverXe 0.9.0, WhateverXe-Graphics 0.4.6, Lilu 1.7.2, ForbiddenItlwm 0.8.0-alpha.1 (Sequoia). Full list: [KEXTS.md](KEXTS.md).

## Credits

- [abdulrahman-software/T14s-Gen-2-11th-Gen-EFI-Hackintosh](https://github.com/abdulrahman-software/T14s-Gen-2-11th-Gen-EFI-Hackintosh): base EFI (Big Sur)
- [BrunoBBS/thinkpad-T14-Gen2-hackintosh](https://github.com/BrunoBBS/thinkpad-T14-Gen2-hackintosh): T14 Gen 2 reference (Sequoia + WhateverXe), `SSDT-PNLF.aml`
- [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe) and [WhateverXe-Graphics](https://github.com/b00t0x/WhateverXe-Graphics)
- [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm), Acidanthera, OpenIntelWireless, VoodooI2C and the other kext authors

If you are an author of any file included here and want it removed or credited differently, please open an issue.
