# Changelog

## 1.0.4 — 2027-01-02

Dedicated F10 header Cheats button, PGO-guided Tier 1–3 CPU & ReBAR optimizations, and `rt = "off"` launcher support:

- **Dedicated F10 header `Cheats` button**: Removed the `Cheats` tab from the F10 overlay's menu tabs (`Graphics | Display | Controls | Key bindings | Advanced`) and moved it to a dedicated header button beside `Close [Esc]`. When `mods\lemonade.dll` (`v0.1.1`) is loaded, clicking `Cheats` closes F10 and opens the Lemonade Cheat Menu directly (showing its live hotkey from `mods\lemonade.ini`). When `lemonade.dll` is absent and built-in hooks are active, it opens the standalone cheats view; otherwise it stays hidden.
- **PGO-guided Tier 1–3 CPU & ReBAR optimizations**:
  - `crates/larp-gpu/src/pieces.rs`: 81-bin TLSF-style size-class free-list index with `[u64; 2]` bitmask (`Space::first_fit` in O(log F)).
  - `crates/larp-gpu/src/draw.rs`: Skip `snapshot.entries` zero-fill on standing `!captured` `stage_lists` fast path; incremental `Built::update_shift` updates and default-on `LARP_PROMOTED_CONTENT_REPLAY`.
  - `crates/larp-gpu/src/descriptor.rs` & `descriptor/host.rs` & `descriptor/stage.rs`: Unrolled 4-way `shape_hash`, `nonzero_raw` shift tracking (`has_raw_shifts()`), default-on `LARP_DESCRIPTOR_SINGLE_PASS` on `x86_64`, and default-on `LARP_STRIPED_SWEEP`.
  - `crates/larp-formats/src/xma.rs`: Borrow `sfb_offsets` and `saved_scale_factors` by reference (avoid 356 B stack copy/subframe).
  - `crates/larp-gpu/src/heapfeed/direct.rs`: Narrowed ReBAR write stripe `SPAN` from `64 KiB` to `16 KiB` for 4× finer conflict granularity.
  - Launcher passes `LARP_OBJECT_DIRECT=1` on Windows Play launches (respecting manual env overrides); enabled `LARP_TEXTURE_AT_CACHE`, `LARP_THIN_SPIN_US=40`, `LARP_SUBRENDER_SKIP_YIELD`, and `LARP_THIN_CAP_16T` by default.
  - Returned `LARP_ASYNC_CLOSE` and `LARP_CBV_SCRATCH_REUSE` to opt-in (`=1`) per `ENG-0004` p99 frame-time findings.
- **Launcher `rt = "off"` support**: Preserves `"rt": "off"` in `launcher-config.json`, profiles, playtest plans, and DXR checks while still repairing invalid values to `"hardware"`.
- **Bundled Lemonade Cheat Menu `v0.1.1`**: Exports `lemonade_open_menu` and `lemonade_menu_key` for direct F10 overlay integration.

## 1.0.3 — 2026-12-28

Launcher reliability fixes, Roaming save discovery, dynamic cheat hotkey display, and hardware-tuned docs:

- **Protect unreadable `launcher-config.json` from accidental overwrite**: Back up damaged or locked `launcher-config.json` files (`launcher-config.json.bak` / timestamped `launcher-config.backup-*.json`) before saving defaults, and block overwrites if creating the backup fails.
- **Busy-close feedback**: Show a clear localized warning across all 13 languages when closing the launcher is refused while a game or update is running.
- **Save finder fixes**: Search `%APPDATA%` (Roaming, including `app.plexiicographer.lemonade\data`) and direct `<folder>\data` directories in addition to `%LOCALAPPDATA%`.
- **Dynamic Cheat Menu hotkey UI**: Read `key` from `mods\lemonade.ini` (e.g. `F9`) instead of hardcoding `F8` in the top bar and Mods view.
- **Documentation**: Update `README.md` with Ryzen (Zen 3+) + NVIDIA RTX (Ampere / ReBAR) goals, CPU/GPU compatibility matrices, and local Ryzen 7 5700X + RTX 3060 ReBAR telemetry.

## 1.0.2 — 2026-12-28

Runtime performance defaults, cheat detour resilience, and PGO tooling fix:

- **Direct GPU heap uploads by default**: Enable `LARP_HEAP_DIRECT` automatically on Resizable BAR / Windows 11 `GPUUploadHeapSupported` hosts (opt out with `=0`/`off`/`false`/`no`), cutting GPU memory upload copy overhead.
- **Persistent texture detiling pool**: Replace per-large-mip `std::thread::scope` spawns in `larp-formats` with a reusable `DetilePool` (`larp-detile-*` workers) with panic propagation.
- **Cheat menu & built-in cheat hardening**: Keep cheat hooks active when un-suspendable OS/driver threads return `SuspendThread == u32::MAX` or `GetThreadContext == 0`, and sync `random_outfit` bounds checks plus `clear_cached_entities()` panic cleanup to `apps/larp/src/cheats.rs`.
- **PGO profiler fix**: Reset LLVM counters (`__llvm_profile_reset_counters()`) after periodic `__llvm_profile_write_file()` flushes in `apps/larp/src/run.rs` (`--features pgo-flush`) so online-merged `.profraw` counters do not overflow `u64`.

## 1.0.1 — 2026-12-28

Audit hardening, Ryzen Zen 3 / NVIDIA Ampere performance optimizations, and full repository cleanup:

- **Stability & safety fixes**: Flush the runtime pipeline cache cleanly on `TerminateProcess(-1, code)`, guard PlayStation `F10` overlay state in `gameinput::playstation`, fix `LoaderLock` leak via RAII `Drop`, cap free fence pools in `residency.rs`, latch failing `SetResidencyPriority` updates to avoid per-frame retry loops, and harden `LoadLibraryExW(..., LOAD_LIBRARY_SEARCH_SYSTEM32)` for `nvapi64.dll` and `avrt.dll`.
- **Launcher & updater hardening**: Keep disabled `mods/lemonade.dll.off` disabled during self-updates, fix upstream benchmark runner download version URL, and remove residual legacy fallback names.
- **CPU, storage & ray-tracing performance**: Enable DirectStorage `topology_v2` worker sizing, ray-tracing scoped barriers (`LARP_RT_SCOPED_BARRIERS`), and BLAS prebuild memoization (`LARP_RT_PREBUILD_MEMO`) by default; suppress single-core title affinity masks outside initial launch; reduce SDL3 controller polling overhead by 4×; zero-initialize `watch.rs` region epochs (~7.3 MiB smaller runtime binary).
- **Lemonade Cheat Menu (`mods/lemonade.dll`)**: Fix `SuspendThread` / `GetThreadContext` detour safety, harden `random_outfit` pointer bounds and cleanup, clear cached entity pointers on `tick()` panic, and fast-path solid interior pixels in `Canvas::rect`.
- **UI & repo cleanup**: Replace settings preset watermark canvas with the Lemonade `L` emblem and clean documentation, build scripts, tests, and workflows.

## 1.0.0 — 2026-12-26

Initial public release of **Lemonade Launcher**:

- **Dark Citrus visual identity**: Standalone `lemonade-launcher.exe` and `lemonade.exe` runtime with custom Lemonade icons, splash screen, and Dark Citrus color theme.
- **Bundled Lemonade Cheat Menu**: Ships `mods/lemonade.dll` and `mods/lemonade.ini` (`F8` / `LB + View`) out of the box with Mods tab toggle support.
- **Full `larp` compatibility & performance stack**: Hardware DXR tier 1.1, offline shader preparation (`Full` / `Balanced` / `Fast`), NVIDIA DLSS / Streamline / Reflex 2 / Resizable BAR direct heaps (`LARP_HEAP_DIRECT`), and integrated audio/VRAM/PSO stall fixes.
