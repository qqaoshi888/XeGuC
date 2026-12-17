# XeGuC

**Intel GuC firmware 70 for the Gen12 Xe-LP iGPU on macOS** · [Português](README.pt-BR.md)

On Alder Lake / Raptor Lake, the iGPU runs on macOS through [WhateverXe](https://github.com/b00t0x/WhateverXe) and Apple's `AppleIntelTGLGraphics` driver. That driver can hand GPU scheduling to the GuC microcontroller, but it only knows the GuC 33 firmware it was built with, which fails to load on these GPUs. So the usual setup forces the host scheduler with `-disablegfxfirmware`.

XeGuC is a [Lilu](https://github.com/acidanthera/Lilu) plugin that makes the firmware path work with Intel's current GuC 70 (the firmware Linux uses on these GPUs). It loads GuC 70 in place of Apple's blob and speaks the GuC 70 interface: context registration and submission, CT buffers, engine reset and recovery, sleep and wake. The firmware also takes over GPU frequency (SLPC) and, optionally, RC6.

> **Warning:** XeGuC patches `AppleIntelTGLGraphics` at fixed offsets, each checked byte for byte first. It was tested on **one machine**: i5-13450HX (UHD 0xA78B), **macOS 26.7.3 (25G342)**, WhateverXe Graphics 0.4.6 (`AppleIntelTGLGraphics` 16.0.32). If a site does not match, the driver is left in firmware mode without a usable GuC and panics at boot. Keep a rescue USB at hand. To go back, add `-disablegfxfirmware` to the boot-args.

## Schedulers

Apple's driver has two firmware schedulers. XeGuC runs both on GuC 70.

| | Scheduler 3 (`IGGuC`), **recommended** | Scheduler 4 (`IGScheduler4`), default |
|---|---|---|
| Boot-arg | `-xeguc-modo3` | none |
| Ordering between apps | on the host, before the work reaches the GPU (as Apple's own firmware does) | `MI_SEMAPHORE_WAIT` inside the GPU work |
| Heavy compute (Vision, Metal) | desktop stays fluid; ten Vision jobs at once, or five + 4K video + Prime Video: 0 CAT, 0 resets, 0 stalls (with the G15 Metal layer) | one Vision job slows the whole desktop |
| After a GuC engine reset | recovers (GuC reload, contexts registered again) | recovers (`gpuRestart`) |
| Tested | 3 machines since 0.2.0 (RPL-HX UHD, ADL-S UHD 770, TGL Iris Xe) | several machines, since 0.1.0 |

Common to both: SLPC 300-1450 MHz, media power gating, Metal, video (Safari 4K, Chrome), sleep and wake. On scheduler 3, GuC 70 is suspended before sleep and reloaded on wake, also when the sleep resets the GT (S0ixStandby).

## Requirements

- Lilu 1.6.4 or newer.
- WhateverXe with XeGuC support, from [rodgod-rr/WhateverXe](https://github.com/rodgod-rr/WhateverXe), branch `modo3-oficial` (works for both schedulers; `g15-guc70` covers scheduler 4 only). The official WhateverXe does not support XeGuC yet.
- WhateverXe Graphics package 0.4.4 or 0.4.6. For Metal compute (Vision, Live Text) on scheduler 3, also the G15 layer from [rodgod-rr/WhateverXe-Graphics](https://github.com/rodgod-rr/WhateverXe-Graphics), branch `g15` (binding-table prefetch, state-cache invalidation after the compute STATE_BASE_ADDRESS and MPS out-of-order dispatch off: the fixes for the CAT errors under heavy compute; run `sudo bash g15/tools/aplicar.sh`).
- `-disablegfxfirmware` **removed** from the boot-args.
- `-wex-tgl-no-posh` in the boot-args (WhateverXe). GuC 70 never runs the POSH/POCS pipe; with POSH left on, RCS work waits on a POCS nobody feeds and ends in CAT errors and a recovery loop (XeGuC#6).

## Known issues (Metal driver)

These come from Apple's Metal driver for this GPU (`AppleIntelTGLGraphicsMTLDriver`), not from GuC 70 or XeGuC:

- **Heavy Metal compute** (several Vision / Core ML jobs at once): the driver lets the kernel unmap compute heaps that
  queued work still uses. On GuC this shows as CAT errors on `GPGPU_WALKER`, which XeGuC recovers; if they keep coming,
  it ends in a panic. The same bug hangs Apple's host scheduler. Use the WhateverXe Graphics G15 layer with `sbasempre`;
  with only `ooo`, six or more parallel Vision jobs bring it back.
- **MPS fused ReLU** (`fusedNeuronDescriptor`) gives wrong results; Vision OCR is not affected.

Under investigation (cause not known yet, not attributed to the Metal driver): an isolated GuC engine failure on RCS
about 4 minutes after boot under heavy load, recovered without a panic and not repeated in the same boot.

## Install

1. Download the zip from [Releases](https://github.com/rodgod-rr/XeGuC/releases) (or `dist/`).
2. Copy `XeGuC.kext` and `XeGuCFirmware.kext` to `EFI/OC/Kexts`.
3. In `config.plist` → `Kernel` → `Add`, after Lilu and WhateverXe: `XeGuC.kext`, then `XeGuCFirmware.kext`.
4. Remove `-disablegfxfirmware` from the boot-args. For scheduler 3, add `-xeguc-modo3 -xeguc-nogucrc -xeguc-prio`.
5. Reboot and check:

```
ioreg -l -d1 -w0 | grep -oE '"(XeGuC|G15Guc70|G15Sched4|G15M3Vigia|G15Guc70Prio)" = [^,}]{0,60}'
sysctl debug.g15g70slpc_info
```

Expected: `"XeGuC" = "Swapped70 70.49.5 (wait 0 ms)"`, `"G15Guc70" = "External"`, SLPC `RUNNING`. On scheduler 3, `G15Sched4` says `Requested3` and `G15M3Vigia` should keep its second value (stalls) at 0; with `-xeguc-prio` the first value of `G15Guc70Prio` is 1.

## Boot-args

| Boot-arg | Effect |
|---|---|
| `-xeguc-modo3` | scheduler 3 (`IGGuC`) instead of 4 |
| `-xeguc-nogucrc` | RC6 by the driver (framebuffer) instead of the GuC; recommended with scheduler 3, as on a Mac |
| `-xeguc-noslpc` | GPU frequency by the driver instead of the GuC |
| `-xeguc-nopg` | no power gating write (`0xA210` stays as the driver left it) |
| `-xegucoff` | XeGuC does not start; also add `-disablegfxfirmware` |

Scheduler 3 only:

| Boot-arg | Effect |
|---|---|
| `xeguc-modo3-panicn=N` | panic with the queue and engine state on the N-th Apple `eventTimeout` (default 0 = never; use 3 to report a hang) |
| `-xeguc-prio` | Apple's context priority to GuC 70 in two bands (Apple 0 -> HIGH, rest -> KMD_NORMAL): WindowServer stays fluid under compute; recommended |
| `-xeguc-prio4` | with `-xeguc-prio`, Apple's four priorities as four GuC bands (testing) |
| `xeguc-dpc=<us>` | GuC time before promoting work waiting in a lower band (1 ms to 5 s, default 500 ms) |
| `-xeguc-finwait` | wait (up to 2 ms) for the previous render context to close before a submission (off by default since beta 4) |
| `-xeguc-modo3-novigia` | no watchdog (50 ms while work is pending, 25 ms confirmation) that re-enables a context stalled on an idle engine |
| `-xeguc-modo3-noslotflush` | stamp slot read without `clflush` |
| `wexg15gucpt=<us>` | GuC preemption timeout per context (default 5 s on scheduler 3, 640 ms on 4); with 640 ms long compute walkers were reset |
| `-xeguc-h2gstrict` | panic when the GuC refuses a mode-set or deregister for a context it no longer knows after a recovery (default: count and go on) |
| `-xeguc-no-sleepfix` | scheduler 3: do not suspend GuC 70 before sleep (and do not force the reload on wake) |
| `-xeguc-no-wakefix` | scheduler 3: do not reload GuC 70 before `IGGuC::systemDidWake` when it wakes up without a running GuC |
| `xeguc-pushpanic=<ms>` | scheduler 3: panic with the state when a submission is stuck longer than this (default 2000, 0 off) |
| `-xeguc-nolivecheck` | scheduler 3: do not check that GuC 70 is READY on submission |

Scheduler 4 only:

| Boot-arg | Effect |
|---|---|
| `-xeguc-finwait` | wait (up to 1 ms) for the previous render context to close before a submission |
| `-xeguc-no-fastv8h` | no own-stamp pass-through and wake on GPU completion |
| `-xeguc-no-e7htfix` | no recovery fix for a context hung at `RING_HEAD == RING_TAIL` |

Diagnostics: `-xeguc-no-c000fix` (watchdog panics on the first non-READY `GUC_STATUS` read), `-xegucnochk` (no panic when firmware mode did not arm), `-xeguc-ccs` (keeps Apple's compute engine on; panics at login, debug only). The development switches (`-wex-g15-guc70-*`) are listed in `src/kern_guc70.cpp`.

## `XeGuC` property

| Value | Meaning |
|---|---|
| `Loaded` → `Armed` | started; driver found and checked |
| `Swapped70 70.x.y (wait N ms)` | GuC 70 loaded in place of Apple's GuC 33 |
| `FwMissing` | XeGuCFirmware.kext not loaded |
| `FwBadCss`, `FwBadSizes`, `FwNotV70` | firmware file not usable |
| `TglSitesMismatch`, `SitesMismatch`, `BlobNotV33` | another `AppleIntelTGLGraphics` version |
| `Off (-disablegfxfirmware)` | off: host scheduler |

## Build

```
DEPS=/path/to/deps bash build.sh
```

`DEPS` holds [MacKernelSDK](https://github.com/acidanthera/MacKernelSDK) and a `Lilu.kext` build. Output in `build/`. Changes per version: [CHANGELOG.md](CHANGELOG.md).

## Contributors

- [@moliyu](https://github.com/moliyu): fastv8h, the recovery fix for a context hung at `RING_HEAD == RING_TAIL`, the GuC `0xC000` watchdog report, the force/lite restore analysis and the rest of XeGuC#4 (end-of-context wait, watchdog); tests on ADL-S UHD 770 (WhateverXe#294).
- [@wh41ev3r](https://github.com/wh41ev3r): scheduler 3 on TGL Iris Xe (9A49), the wake panic report and its analysis (XeGuC#3), and the submission page-fault spin and its pointer to `g15SbaBatch` (XeGuC#5).
- [@qqaoshi888](https://github.com/qqaoshi888): the Preview RAW zoom freeze report and the confirmation on TGL Iris Xe / macOS 15.8.2 (WhateverXe#294).
- [@bruce286](https://github.com/bruce286): the first Display 13 / RPL-P Iris Xe (A7A0) bring-up report and the POSH analysis (XeGuC#6).
- [@lymzzyh](https://github.com/lymzzyh): the Lilu 4 KB limit report with XeGuC (WhateverXe#294).
- [@b00t0x](https://github.com/b00t0x): WhateverXe and WhateverXe Graphics, which XeGuC builds on.

## Firmware and license

`firmware/tgl_guc_70.bin` is Intel's file from [linux-firmware](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git) (`i915/tgl_guc_70.bin`), redistributed unmodified under [LICENSE.i915](firmware/LICENSE.i915); see [WHENCE](firmware/WHENCE).

XeGuC: MIT ([LICENSE](LICENSE)). The GuC interface follows the Linux i915/xe drivers (MIT).
