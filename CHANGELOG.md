# Changelog

All notable changes to XeGuC. Patch sites are for `AppleIntelTGLGraphics` 16.0.0 (WhateverXe Graphics package 0.4.4);
each one is checked byte for byte before it is used.

## [0.2.0] - 2026-12-17

First stable release of scheduler 3 (`IGGuC`) on GuC 70, with everything from the 0.2.0 betas. Recommended boot-args:
`-xeguc-modo3 -xeguc-nogucrc -xeguc-prio`, plus WhateverXe's `-wex-tgl-no-posh` (required: GuC 70 never runs POSH/POCS,
see #6). Tested here with six parallel Vision jobs for 11 min: 0 CAT, 0 context
resets, 0 watchdog stalls, 192k submissions with the longest at 840 us, GuC READY in every check; reports on ADL-S
UHD 770 and TGL Iris Xe (macOS 15.8 and 26.7).

### Known issues (Metal driver, not GuC)
- Under heavy Metal compute (several Vision/Core ML jobs at once) Apple's `AppleIntelTGLGraphicsMTLDriver` lets the kernel
  unmap compute heaps that queued work still uses: CAT errors on `GPGPU_WALKER`, recovered by XeGuC, and a panic if they
  keep coming. The same driver bug hangs Apple's host scheduler. Keep the WhateverXe Graphics G15 layer on with
  `sbasempre`; with only `ooo`, six or more parallel Vision jobs bring it back.
- MPS fused ReLU (`fusedNeuronDescriptor`) gives wrong results on this driver (reported by @moliyu); Vision OCR is not
  affected.

### Under investigation
- An isolated GuC engine failure on RCS about 4 minutes after boot under heavy load, recovered without a panic and not
  repeated later in the same boot. The cause is not known yet and is not attributed to the Metal driver (candidates:
  the first dGPU GC6 entry, a power policy change around that time, or GuC/XeGuC's reaction to it).

### Fixed
- Submission spinning in `kernel_trap -> vm_fault_page` while holding the queue lock (#5, thanks @wh41ev3r; also seen
  here on 15/12): the media-batch SBA workaround (`g15SbaFix`, Wa_1607854226) created up to five kernel mappings per
  batch buffer (four PPGTT levels and the batch page) without prefault on every RCS submission, and the first access
  went through the physical descriptor's pager fault. Page-table and batch reads now go through `IOMappedRead` (the
  kernel physical map, no mapping and no fault), and only a batch that actually matches the media pattern to rewrite is
  mapped, prepared and prefaulted; if that mapping does not come up, the batch is left alone.
- Scheduler 3: the H2G/G2H waits counted loop turns (`us += 10`) instead of time. With slow MMIO (GT stuck, forcewake
  without ack) "1 s" could become minutes, holding WindowServer inside the submission until Apple's watchdog restarted
  the Mac with no panic log. The waits now also stop on the clock.

### Added
- Scheduler 3 submission watchdog: every `IGGuC::push` is timed; the scheduler-3 watchdog checks, before taking the
  queue lock, whether a submission has been in progress longer than `xeguc-pushpanic=<ms>` (default 2000, 5x during a
  recovery, 0 disables) and then panics with the state (stage, last H2G operation, C000, forcewake ack, CTB heads/tails,
  last context, RCS ring) instead of letting WindowServer hang. `G15M3Push` = submissions, longest (us), slow (>100 ms),
  last slow, GuC checks, GuC found not READY, last C000.
- GuC liveness check on submission (at most every 500 ms, under the submission's forcewake): if GuC 70 is not READY
  (confirmed with forcewake), a full recovery is requested instead of waiting on a dead GuC. `-xeguc-nolivecheck`
  disables it. `G15M3Push` is published with the watchdog every ~2 s.

## [0.2.0-beta.4] - 2026-12-15

Recommended boot-args on scheduler 3: `-xeguc-modo3 -xeguc-nogucrc -xeguc-prio`.

### Changed
- Force restore and lite restore are no longer enabled together (PR #4 item 1, thanks @moliyu). Since v8h28 XeGuC set
  both `CTX_DESC_FORCE_RESTORE` in the context descriptor and `GUC_CTL_ENABLE_LITE_RESTORE` in the GuC control params;
  i915 uses only force restore and Xe only lite restore. Default is now i915's (force 1, lite 0).
  `-wex-g15-guc70-nofr` gives Xe's (force 0, lite 1), `-wex-g15-guc70-lite` forces lite on, `-wex-g15-guc70-nolite`
  still turns it off. `G15Guc70Restore` = [force, lite]. moliyu's result on UHD 770 (0x4680, two displays, lite off):
  watchdog stalls from 62 stalls / 119 kicks in 36 min to 0 in 235k submissions.

- Scheduler 3, rest of PR #4 (thanks @moliyu): the end-of-context wait (`g15FinWait`, a 2 ms spin under the queue lock)
  is off by default once force restore and lite restore are no longer both on (`-xeguc-finwait` turns it on,
  `-xeguc-modo3-nofinwait` off); when on, it runs only for submissions that really go to the GuC (not held, banned or
  dead) and inside the forcewake of the release path. The watchdog (`G15M3Vigia`) scans the queue in RAM first (no
  forcewake or MMIO while nothing is pending), checks every 50 ms while work is pending and confirms a stall over a
  25 ms window (same ring start/head and the same context LRC head) before kicking, instead of 2 x 250 ms. Policy in
  `src/kern_m3_lite_restore_policy.hpp`, host tests in `tests/test_m3_lite_restore_policy.cpp` (moliyu's files).

### Added
- `-xeguc-prio` (scheduler 3): Apple's context priority (`IGAccelCommandQueue::setPriority`, `hc+0x78`) goes to
  GuC 70, at registration and on change (`UPDATE_CONTEXT_POLICIES` with KLV 0x2003, as i915). Two bands: Apple 0 ->
  HIGH, the rest -> KMD_NORMAL. Before, every context was KMD_NORMAL and WindowServer shared the render engine evenly
  with compute (slow animations under Vision). `G15Guc70Prio` counts registrations and changes per priority;
  `G15Guc70PrioList` lists pid, Apple priority, class and id of the priority 0/1 contexts. Result here, 5 Vision jobs
  ~10 min: 0 CAT, 0 resets, fluid desktop.
- `xeguc-dpc=<us>` (1 ms to 5 s): GuC 70 `dpc_promote_time`, the time after which the GuC promotes work left waiting in
  a lower priority band (default 500 ms, as i915). `G15Guc70Dpc` shows the value in use.
- `-xeguc-prio4`: with `-xeguc-prio`, use Apple's four priorities as GuC bands (0 KMD_HIGH, 1 HIGH, 2 KMD_NORMAL,
  3 NORMAL) instead of the default two (Apple 0 -> HIGH, rest -> KMD_NORMAL). For testing with a short `xeguc-dpc`.

## [0.2.0-beta.3] - 2026-12-13

### Fixed
- Scheduler 3: wake from a sleep state that resets the GT (S0ixStandby / S0i2.0) panicked in `IGGuC::loadBinary`
  ("Failed to load graphics firmware binary, STATUS = 0x830000EC"; #3, thanks @wh41ev3r). `IGGuC::systemDidWake` now
  goes through XeGuC first: if GuC 70 is not READY it is reloaded and the contexts re-registered before Apple's code
  runs, so Apple skips its own `loadBinary` and the rest of its wake path (scheduler, interrupt bridge, wake message)
  still runs. `-xeguc-no-wakefix` disables it.
- The wake reload is no longer counted by the recovery brake (10 recoveries in 60 s) and does not ban tasks, and it
  retries twice (100 ms apart) before panicking, since the GT may still be coming up.

### Changed
- Scheduler 3: before sleep, after Apple's `systemWillSleep`, XeGuC suspends GuC 70 like i915's `intel_guc_suspend`
  (MMIO `CLIENT_SOFT_RESET`), and reloads it on wake. The GPU no longer sleeps with GuC 70 mid-switch, and the reload
  path from #3 runs on every sleep. `-xeguc-no-sleepfix` disables it.
- `G15M3WakeFix`: wakes, reloads, C000 on wake, C000 after, extra reload attempts, sleeps, GuC suspends, last
  suspend response, sleeps without a READY GuC.

## [0.2.0-beta.2] - 2026-12-13

Same reference system. Tested on scheduler 3 with the WhateverXe Graphics G15 layer (`g15` branch, compute SBA fixes):
ten Vision jobs at once for 13 min, and five Vision jobs + 4K video in Safari + Prime Video in Chrome, with 0 CAT,
0 context resets, 0 recoveries and 0 stalls.

### Fixed (scheduler 3)
- Held work is no longer merged when one context holds more than 512 segments: segments now come from a shared pool
  (4096 blocks of 64). Merging mixed the wait of one submission with the write of another and built false cycles in the
  queue (panic with the engines idle). Held-context table 256 -> 1024. Counters in `G15M3Seg`.
- After a GuC recovery, a mode-set or deregister refused for a context the GuC no longer knows is counted
  (`G15M3H2GTol`) instead of panicking; `-xeguc-h2gstrict` restores the panic.
- GuC preemption timeout defaults to 5 s on scheduler 3 (was 640 ms; Linux Xe uses 7.5 s on compute engines). Long
  compute walkers were reset (CONTEXT_RESET and ENGINE_FAILURE without any CAT). `wexg15gucpt=<us>` still overrides it.

### Added
- On a CAT error, the batch being executed is read through the context's page tables and the last STATE_BASE_ADDRESS,
  interface-descriptor load, walker and VFE before it are kept, with the base or address that falls in the freed
  mapping (`G15Guc70CatBb` and the panic text). Diagnostics only.

## [0.2.0-beta] - 2026-12-12

Branch `modo3-oficial`. Same reference system (macOS 26.7.3 25G342, i5-13450HX, UHD 0xA78B); `XeGuCFirmware.kext` unchanged.

### Added
- Scheduler 3 (Apple's `IGGuC`) on GuC 70, opt-in with `-xeguc-modo3` (needs WhateverXe `modo3-oficial`): host FIFO per stamp
  index with no out-of-order exits (256 held contexts), end-of-context wait before render submissions (on by default in
  scheduler 3, 2 ms), 250 ms watchdog that re-enables a context left stalled on an idle engine, `clflush` before reading the
  stamp slot. Counters in `G15Guc70M3`, `G15M3Vigia`, `debug.g15g70fin_info`.
- Panic text for scheduler 3 hangs (`xeguc-modo3-panicn=N`, off by default): held queue with each wait, engine state after
  forcewake, last CAT errors with the page owner and `0x20E4`.

## [0.1.1] - 2026-12-09

Reference binaries for macOS 26.7.3 (25G342), tested on an i5-13450HX (UHD 0xA78B). `XeGuCFirmware.kext` is unchanged
(still 0.1.0, same `tgl_guc_70.bin`); only `XeGuC.kext` changes.

### Added
- fastv8h (by moliyu, WhateverXe#294): the v8h serialisation lets a context run straight through when it waits on its own
  earlier stamp (FIFO within one ring), coalesces pump passes, and wakes held work from `signalStampUpdate` (GPU
  completion) instead of only the 1 ms timer. One more Lilu route. Counters in `G15Guc70V8hFast`, route state in
  `G15Guc70SigPatch`; `-xeguc-no-fastv8h` turns it off.

### Fixed
- Step 7 recovery loop when the hung context sits at `RING_HEAD == RING_TAIL` (trailing `PIPE_CONTROL`/POCS, CAT error,
  `ENGINE_FAILURE` 31-32 times, then the "recuperacao em laco" panic) (by moliyu, WhateverXe#294): `RING_CTL` and
  `RESET_CTL` are read before the reset to find the guilty context; it, and an already banned context that is guilty
  again, is discarded instead of being resubmitted. No new Lilu route. Counters in `G15Guc70E7HtFix`;
  `-xeguc-no-e7htfix` turns it off.
- Watchdog false panic "GuC saiu do READY (c000)" (WhateverXe#294, reported by moliyu): `GUC_STATUS` (0xC000) is in the
  FORCEWAKE_GT domain, and read without forcewake it can catch a GuC RC6 transition (UKERNEL 0x01) on a healthy GPU.
  A non-READY raw read is now confirmed with forcewake GT (own bit 8) for up to 20 ms; a confirmed non-READY GuC goes to
  full recovery instead of a panic (panic only with `-wex-g15-guc70-hangpanic`). The 3 s post-wake check uses the same
  confirmation. Counters in `G15GucC000Fix` (transient, confirmed); `-xeguc-no-c000fix` restores the old behaviour.

## [0.1.0] - 2026-12-05

First public version. Reference binaries for macOS 26.7.3 (25G342), tested on an i5-13450HX (UHD 0xA78B).

### Added
- GuC 70 in place of Apple's GuC 33 (firmware from `XeGuCFirmware.kext`, Intel's `tgl_guc_70.bin` 70.49.5).
- GuC 70 interface: ADS (with engine register save/restore and capture lists), CT buffers, context registration and
  submission, completion and interrupts, workarounds, engine reset/recovery, sleep/wake.
- SLPC (GPU frequency by the firmware), GuC RC6 and media power gating (render not gated), on by default.
- No boot-args needed; WhateverXe (with XeGuC support) enters firmware mode when it sees XeGuC.
