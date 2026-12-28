# Changelog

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
