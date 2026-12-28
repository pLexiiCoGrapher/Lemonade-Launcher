# Lemonade Launcher

**[GitHub Repository](https://github.com/pLexiiCoGrapher/Lemonade-Launcher)** · **[Releases & Downloads](https://github.com/pLexiiCoGrapher/Lemonade-Launcher/releases)** · **[Lemonade Cheat Menu](https://github.com/pLexiiCoGrapher/Lemonade-Menu)**

> [!CAUTION]
> **Official downloads only:** Download **Lemonade Launcher** only from **[pLexiiCoGrapher/Lemonade-Launcher Releases](https://github.com/pLexiiCoGrapher/Lemonade-Launcher/releases)**. Always verify your download against `SHA256SUMS.txt` from the same release before running it.

**Lemonade Launcher** is a standalone Windows x64 `larp` Xbox Series compatibility layer and launcher. It ships with a custom **Dark Citrus** visual theme, geometric lemon branding, unified launcher UI (`lemonade-launcher.exe`) and runtime (`lemonade.exe`), and bundles the **[Lemonade Cheat Menu](https://github.com/pLexiiCoGrapher/Lemonade-Menu)** (`mods/lemonade.dll`) out of the box.

**This repository and its release ZIP contain no original game files, game code, game assets, saves, caches, or proprietary SDK binaries.** Supply your own copy of the Xbox Series title. The project is independent of the game's developer and publisher. The layer uses replacement HLSL written by hand or adapted from the layer's own shader translation output. See `shaders/replace/README.md` in the source tree.

## Built-in Lemonade Cheat Menu (`mods/lemonade.dll`)

- **Included by default:** Every Lemonade Launcher release bundles [`mods/lemonade.dll`](https://github.com/pLexiiCoGrapher/Lemonade-Menu) and a default `mods/lemonade.ini` (`key = F8`, `size = 100`).
- **Hotkeys in game:** Press **`F8`** on keyboard or **`LB + View`** on controller to open and navigate the cheat menu overlay.
- **Manage in launcher:** Toggle it on/off at any time in **Mods**, or customize `key` (`F1`–`F12`) and `size` (`50`–`200`) in `mods\lemonade.ini`.

## Project Goal & Hardware Architecture Focus

- **Primary Goal:** Smooth **1080p 60+ FPS** (and **60–110 FPS** with DLSS Quality + MFG 2×) on **Windows 11 x64 + AMD Ryzen + NVIDIA RTX** hardware over native DirectX 12 + Resizable BAR, while preserving warm shader/pipeline caches and bundling the Lemonade Cheat Menu out of the box.
- **AMD Zen 3+ CPU Tuning (`x86-64-v3` release / `-C target-cpu=znver3` source builds):**
  - Full AVX2 / BMI2 / FMA compilation target (`znver3` local build ID support), lifting console single-core affinity masks outside initial boot in `placement.rs`, and DirectStorage `topology_v2` worker sizing tuned for 8C/16T+ processors.
  - Persistent `DetilePool` (`larp-detile-*`) worker threads replacing per-mip thread spawns in `larp-formats`, 4× lower SDL3 controller polling overhead, and zero-initialized `watch.rs` epochs (~7.3 MiB smaller runtime binary).
- **NVIDIA Ampere+ GPU & Resizable BAR (`D3D12_HEAP_TYPE_GPU_UPLOAD`) Tuning:**
  - `LARP_HEAP_DIRECT` enabled by default on Resizable BAR / Windows 11 24H2+ `GPUUploadHeapSupported` hosts (~`27.5 MB/frame` written directly into VRAM across a 16 GB `BAR1` window).
  - Scoped ray-tracing UAV barriers (`LARP_RT_SCOPED_BARRIERS`) and BLAS prebuild memoization (`LARP_RT_PREBUILD_MEMO`) enabled by default, paired with explicit VRAM budgeting (`--card-budget 10240` on 12 GB cards), Streamline DLSS Quality, `dlssInt8 = auto-precision`, `frame_warp = off`, and `vsync = false` + `allowTearing = true` for hitch-free frame pacing.

### CPUs That Benefit

| CPU Family | Recommended Models | Why It Benefits |
| :--- | :--- | :--- |
| **AMD Ryzen Zen 3 (Primary Target)** | Ryzen 5 5600 / 5600X, Ryzen 7 5700X / 5700X3D / 5800X / 5800X3D, Ryzen 9 5900X / 5950X | Full benefit from multi-core `placement.rs` affinity lifting, `topology_v2`, `DetilePool`, AVX2/BMI2/FMA, and optional `-C target-cpu=znver3` builds |
| **AMD Ryzen Zen 4 / Zen 5** | Ryzen 7000 / 9000 Series | Full `x86-64-v3` release + optional `-C target-cpu=native` + all multi-core, DirectStorage, and `DetilePool` optimizations |
| **Intel 12th–14th Gen / Core Ultra** | Core i5/i7/i9-12xxx / 13xxx / 14xxx & Core Ultra | Full `x86-64-v3`, `DetilePool`, `topology_v2`, plus `LARP_BG_ECORES` hybrid P/E-core placement |
| **Earlier x86-64-v3 CPUs** | AMD Ryzen 3000 (Zen 2), Intel 8th–11th Gen | Supported on portable `x86-64-v3` builds; gains `DetilePool`, reduced SDL polling, and `LARP_HEAP_DIRECT` when paired with a ReBAR platform |

### GPUs That Benefit

| GPU Architecture | Recommended Models | Why It Benefits |
| :--- | :--- | :--- |
| **NVIDIA Ampere + ReBAR (Primary Target)** | RTX 3060 12 GB *(reference system)*, RTX 3060 Ti, RTX 3070 / 3070 Ti, RTX 3080 (10/12 GB), RTX 3080 Ti, RTX 3090 / 3090 Ti | Hardware DXR Tier 1.1, Mesh Shaders, SM 8.6 DLSS + MFG-Unlocker (`2×–4×`), and full `BAR1` `LARP_HEAP_DIRECT` direct VRAM writes (12 GB+ cards keep full asset pools resident with zero residency stalls) |
| **NVIDIA Ada Lovelace & Blackwell** | RTX 4060 / 4060 Ti (16 GB) / 4070 / 4070 Super / 4070 Ti Super / 4080 / 4090, RTX 5060–5090 | Native DLSS Frame Generation / Multi Frame Generation, full ReBAR `LARP_HEAP_DIRECT`, and DXR scoped barriers |
| **NVIDIA Turing** | RTX 2060 Super / 2070 / 2080 / 2080 Ti | DXR Tier 1.1, Mesh Shaders, DLSS + MFG-Unlocker (automatically uses the copy-queue upload path when ReBAR is absent) |
| **AMD Radeon (Experimental)** | RX 6000 / 7000 / 9000 Series (RDNA 2/3/4) | Benefits from `DetilePool`, `topology_v2`, and `LARP_HEAP_DIRECT` with SAM/ReBAR on Windows drivers exposing `GPUUploadHeapSupported`; primary validation targets Windows + Ryzen + NVIDIA RTX |

## Community & source

- Launcher & releases: [github.com/pLexiiCoGrapher/Lemonade-Launcher](https://github.com/pLexiiCoGrapher/Lemonade-Launcher)
- Standalone cheat menu: [github.com/pLexiiCoGrapher/Lemonade-Menu](https://github.com/pLexiiCoGrapher/Lemonade-Menu)

## Requirements

- **Primary Windows Target:** **AMD Ryzen 5000+ (Zen 3 or newer)** / `x86-64-v3` CPU with AVX2, **Windows 10 or 11 x64** (Windows 11 24H2+ recommended for `D3D12_HEAP_TYPE_GPU_UPLOAD`), and **NVIDIA RTX** (Ampere RTX 3060 12 GB+ with **Resizable BAR** enabled recommended) or **AMD Radeon RX 6000+ (RDNA 2+)** with **8 GB or more of VRAM**. GPUs without mesh shaders may show missing objects.
- ⚠️ AMD Radeon support is experimental (RDNA 2 or newer). Even high-end GPUs may crash, show missing textures or fail to start. Start with FSR and frame generation off.
- Selected Radeon RX 7000 cards enable the car glass shader by default. RX 6000, RX 9000 and unrecognized Radeon devices skip it because some drivers hang or crash during compilation. Car windows may appear dark or flicker when it is skipped. Set `LARP_AMD_GLASS_PREPASS=0` before starting the launcher to disable the shader on other Radeon cards.
- Windows 10 or 11 x64 and an x86-64-v3 CPU with AVX2. For experimental Linux support, see the [Linux guide](linux/README.md).
- A Direct3D 12 GPU and driver with enhanced barriers, Shader Model 6.6, Resource Binding Tier 3 for direct descriptor indexing, and support for 32-lane waves. Hardware ray tracing requires DXR. The benchmark telemetry below was measured on a **Ryzen 7 5700X + RTX 3060 12 GB (Resizable BAR 16,384 MiB)**. Other GPUs, drivers, and the Series X preset may behave differently. [Direct3D 12 descriptor indexing requirements](https://microsoft.github.io/DirectX-Specs/d3d/HLSL_SM_6_6_DynamicResources.html#device-capability).
- On Windows, Microsoft Direct3D 12 Agility SDK 1.620.2 beside the executable. The downloader also offers DLSS, FidelityFX, Streamline, and SDL3 for the features you use.

## Quick start

For a per-user Windows installation, download `Lemonade-Setup.exe` and `SHA256SUMS.txt` from the same release. Compare the installer hash using `Get-FileHash -Algorithm SHA256 .\Lemonade-Setup.exe` before running it. Choose a dedicated Lemonade folder.

For a portable installation, download `lemonade-win64.zip` and `SHA256SUMS.txt` from the same release. Compare the listed hash with the output of `Get-FileHash -Algorithm SHA256 .\lemonade-win64.zip`, then extract the ZIP to a writable folder outside your game directory.

To keep launcher settings beside the executable, create an empty file named `lemonade-portable.txt` next to `lemonade-launcher.exe` before first launch. Existing saves and settings stay where they are.

New installations follow the Windows display language. Choose **Settings → Launcher → Language** to switch languages or return to **System Default**. This setting only changes the launcher. The game has its own text and subtitle setting.

With multiple controllers connected, Auto checks for duplicate input from remapping software. This can delay PlayStation buttons and triggers by about 16 ms. Two simultaneous button presses on different controllers can look like a duplicate.

If a PlayStation controller does not respond, install **SDL3** under **System → Runtimes** and choose **SDL** under **Settings → Controls → PlayStation controller input**. Restart the game. **Native** gives the controller priority and pauses other controllers while it reports input. **Auto** respects your existing environment overrides. Switching input modes keeps your saved trigger and vibration preferences.

If the mouse pointer stays visible while you use a controller, try setting `LARP_HIDE_PAD_CURSOR=1`. You can also edit `bindings.ini` during play. The game reloads saved changes automatically.

### GUI launcher

Keep `lemonade-launcher.exe` beside `lemonade.exe`. The single-window launcher opens with Dark Citrus branding and the Lemonade startup splash.

1. Choose your game folder in **Settings → Launcher → Folders**. You can also change the paths for saves, settings and the shader cache there.
2. The launcher automatically installs missing runtimes recommended for your GPU. Open **System → Runtimes** to install optional components or select **Repair** for files that fail verification. To manage downloads yourself, turn off **Install runtimes automatically** in **Settings → Launcher**.
3. In **Settings → Graphics**, choose a console profile under **Console quality** and a separate **Quality preset**. **Undo** restores only the settings affected by your last profile or preset change in this session.
4. Set resolution, HDR and the frame rate limit in **Settings → Display**. Remap keys in **Settings → Controls → Key bindings**. Changes save automatically. Select **Play** to start the game.

If the launcher reports a missing Microsoft Edge WebView2 Runtime, install or repair the Evergreen Runtime and reopen the launcher. The `lemonade.exe` command line works without WebView2.

To watch the opening videos, turn off **Settings → Game → Skip intro videos** before starting the game.

**Go back to an older version** in **Settings → Launcher → Version → Other versions**. Select an eligible stable release, then confirm **Install and restart**. This changes the Lemonade launcher and runtime together. Game files, saves and caches stay in place. Older launchers may ignore newer settings, so keep a copy of custom settings and shaders. Use **Check for updates** to return to the latest release.

### In-game settings and performance

- **F9** is the default performance overlay key. It cycles through the compact overlay, the full overlay and off. Both show the running Lemonade version, FPS and frame time. The full view plots the last 120 frames and marks hitches with a dot and their duration.
- **F10** opens **Graphics**, **Display**, **Controls**, **Key bindings** and **Advanced**. Click a tab, scroll the list and drag sliders, or use Tab and the arrow keys. On a controller, use the shoulder buttons and D-pad. The info panel shows when each change takes effect. Set the resolution in the launcher before starting the game.
- **F8** (or **LB + View** on a controller) opens the bundled **Lemonade Cheat Menu** (`mods/lemonade.dll`).
- To restore one setting, choose **Reset to default**, press Delete or use X on a controller. A lemon-gold dot marks a saved value that differs from the default.

**Rain fix** is on by default on game version 1.0.2.1. It restores missing rain in free roam and leaves mission and cutscene weather alone. Turn it off under **Settings → Game → Fixes** in the launcher or set `LARP_RAIN_FIX=0` for direct launches. **F10 → Graphics → Effects → Rain fix** overrides that choice immediately. Reset it to default to follow the launcher or environment again.

**Smooth frame pacing** keeps frames evenly spaced when the game runs below the frame rate limit. It is on by default and may add a little input delay. Change it under **F10 → Graphics → Smoothness and response** or **Settings → Display → Screen** in the launcher. Direct `lemonade.exe` launches also accept `LARP_FRAME_PACING=0`, which overrides `frame_pacing` in `settings.ini`. On Windows, the launcher clears this variable.

Find these settings under **F10 → Display → Overlays**. The launcher also offers the overlay key, size and alerts under **Settings → Display → Overlays**.

- **Performance overlay key** changes the shortcut immediately. Choose **Off** to disable the shortcut while keeping the launch setting independent. The overlay takes priority over other shortcuts on the same key, including the **F11** alert control. **F10** stays reserved for settings. In `settings.ini`, set `panel_key = f12` or `panel_key = off` under `[picture]`. For direct launches, `LARP_PANEL_KEY` overrides this setting.
- **Performance overlay size** scales the panel from 75% to 200% (default 100%). Enable **Performance overlay** in the launcher to see the size control there. The panel shrinks to fit. `LARP_PANEL_SCALE` overrides the saved size.
- **Performance overlay position** moves the panel to any corner. The default is top left. Set `LARP_PANEL_POSITION` to `top-left`, `top-right`, `bottom-left` or `bottom-right` to override `panel_position`.
- **Settings menu size** scales F10 from 75% to 115% (default 100%). `LARP_MENU_SCALE` overrides `menu_scale`.
- **Overlay opacity** sets the background of the performance overlay, settings menu and notices from 40% to 100% (default 80%). `LARP_OVERLAY_OPACITY` overrides `overlay_opacity`. Both percentage overrides accept `85`, `85%` or `0.85`. F10 saves these choices in `settings.ini`.
- Open **F10 → Display → Performance alerts** to change the default **Auto** mode. Press **F11** during a warning to dismiss alerts until you restart the game. **Always** shows what limits FPS at the top of the screen. In this mode, **F11** hides or shows the bar. Choose **Off** to stop alerts.

### First-person camera

On game version 1.0.2.1, turn on **First-person view** under **F10 → Display → Camera** or **Settings → Game → Camera** in the launcher. **F7** switches views. **First-person field of view** sets the horizontal angle at 16:9 from 70° to 120°. Zoom and camera effects can change the visible angle. Use **Reset to default** in F10 to restore the original angle.

### HDR

Turn on HDR in Windows, enable **HDR** in **Settings → Display**, then restart the game. Adjust the four sliders there or under **F10 → Display → Brightness and HDR** while playing. Each slider overrides the game’s HDR menu until you reset it to default.

- **Peak brightness** (`hdr_peak_brightness`) sets the brightest highlights. Match your display's peak brightness. Choose 400 to 2000 nits in steps of 100, or 2500, 3000 or 4000. The game defaults to 1000.
- **Black level** (`hdr_black_level`) controls shadow depth. Lower values give deeper blacks.
- **Picture brightness** (`hdr_brightness`) controls overall brightness within the peak limit. Both brightness and black level range from 0 to 100 in steps of 5 and default to 50.
- **HUD brightness** (`hdr_paper_white`) sets the brightness of the HUD, menus and overlays. Choose 80, 100, 120, 150 (default), 180, 203, 250, 300, 400 or 500 nits. Direct `lemonade.exe` launches also accept `LARP_HDR_PAPER_WHITE` from 80 to 500. The launcher clears this variable, so use the slider when launching from there.

If the picture starts dim, change **Picture brightness** under **F10 → Display** and change it back. The game normally gets a one-frame black level adjustment shortly after the world appears to refresh its HDR settings. Set `LARP_HDR_REFRESH=0` to disable this startup workaround for troubleshooting.

### Linux launcher

Windows and Linux use the same Tauri launcher. On Linux, install GTK 3 and WebKitGTK 4.1, extract `lemonade-linux-x86_64.tar.gz` on a Linux filesystem and run `./lemonade-launcher` inside the extracted `lemonade` directory. In **System**, choose Proton with umu or an initialized Wine prefix for the Windows runtime, then select **Check setup**. Linux support is experimental. See the [Linux guide](linux/README.md) for dependencies, manual updates and command-line helpers.

### Command line

Open PowerShell in the extracted folder. This example downloads the Direct3D runtime, DLSS, Streamline, MFG-Unlocker (for RTX 20/30/40 DLSS Frame Generation), FidelityFX, and SDL3. Use `-Components D3D12` for the Direct3D runtime alone. The downloader verifies pinned SHA-256 digests and saves upstream license terms beside them.

```powershell
.\scripts\get-runtimes.ps1 -Components D3D12,DLSS,Streamline,MFG,FSR,SDL3
$env:LARP_DLSS_PATH = Join-Path $PWD.Path 'dlss'
$env:LARP_STREAMLINE_DIR = Join-Path $PWD.Path 'streamline'
$env:LARP_MFG_UNLOCKER = Join-Path $PWD.Path 'mfg\MFGUnlocker.dll'
$env:LARP_FSR_PATH = Join-Path $PWD.Path 'fsr'
$env:LARP_RESOLUTION = '1920x1080'
$env:LARP_FRAME_RATE = '60'
.\lemonade.exe run 'F:\Games\Xbox Series Title\game_scarlett_master.exe' --execute --console series-s
```

Run `.\lemonade.exe config` to see the active data and cache paths. On Windows they default to `%LOCALAPPDATA%\larp\data` and `%LOCALAPPDATA%\larp\cache`. If a `data` or `cache` folder already exists beside `lemonade.exe`, as in a portable installation, that folder is used instead, and the launcher picks it up on first run too. Set `LARP_DATA_DIR` and `LARP_CACHE_DIR` to use other locations outside the source checkout.

### DLSS 5 Neural Rendering

Neural Rendering is experimental and off by default. It requires native Windows, an active upscaler and a current NVIDIA driver. Install the model under **System → Runtimes**. GeForce RTX 50 and recognized RTX PRO Blackwell workstation and laptop GPUs require a signed NVIDIA model and confirmation from NGX. GeForce RTX 20/30/40 and recognized RTX A-series and RTX Ada workstation and laptop GPUs prefer the signed model and can use the SHA-256-verified openNR fallback with driver 610.88 or newer. A model number alone, such as RTX 5000, does not identify the architecture.

### Native DLSS Frame Generation on RTX 20/30/40/50 (Built-in MFG-Unlocker)

On NVIDIA RTX GPUs (including RTX 20/30/40 series), the launcher integrates [Universal MFG-Unlocker v1.7.3](https://github.com/dashdogy/MFG-Unlocker) directly alongside NVIDIA Streamline so you get **native DLSS Frame Generation (2×–4×) + NVIDIA Reflex** with much higher visual quality than FSR Frame Generation:

```ini
upscaler = dlss
upscaler_mode = quality
frame_generator = dlss
frame_generation = 2x
reflex = on
```

Game Default (TAAU) uses the game’s own upscaler. At 1920×1080 it renders at 1280×720. Existing `upscaler = off` settings keep this behavior.

`upscaler_mode` takes `native` (DLAA with DLSS), `ultra quality`, `quality`, `balanced`, `performance` or `ultra performance`.

For Series S DLAA, select an output resolution up to 2560×1440, then choose DLSS and Native / DLAA. Auto works if it selects DLSS. Native mode is experimental on Series S and falls back to Quality if the memory checks fail.

With DLSS, FSR or XeSS, Auto selects Quality on Series S and Performance on Series X. Scaled render sizes round to whole 16-pixel tiles to keep reflection buffers aligned: at 1920×1080, Quality renders at 1280×720 and Performance renders at 960×544 on either profile (1920×1088 for Series X Performance at 3840×2160). DLAA uses the exact output resolution. The launcher shows the expected input size beside each mode. Open the performance overlay to see the game’s actual render and output sizes. The separate DLSS model preset changes how DLSS processes the image.

**XeSS frame generation** requires **Intel XeSS** from **System → Runtimes**. In **Settings → Graphics**, set **Frame generation** to **2x**, then select **XeSS** under **Frame generation type** on NVIDIA or AMD. Restart the game. You can keep DLSS as your upscaler. This selects Intel’s swap chain and skips MFG Unlocker. It does not load a separate XeSS engine from an external SM86 pack.

FSR is also available for both upscaler and frame generator (`frame_generator = fsr`, `frame_generation = 2x`). The benchmark figures below count native rendered frames with frame generation disabled.

### PC recommendations and save imports

Open **System → Health → PC recommendations** to check the page file, GPU selection, driver, NVIDIA shader cache profile, hardware-accelerated GPU scheduling, game files, controller remappers, overlays, RAM, disk space and VRAM settings. **Apply all recommended** applies eligible fixes together. Page file and GPU scheduling changes require administrator approval and a restart.

To import LarpCity saves, open **Saves**. The launcher backs up your current Lemonade saves before importing.

### Mods

Open **Mods → Folders** in the launcher and select **Open folder**. Copy trusted `.dll` or `.asi` files directly into the `mods` folder beside `lemonade.exe`. Return to the launcher to refresh the list. Mods can access your files and run code on your PC.

Close the game before switching mods on or off. The next launch uses the enabled files. Check **System → Logs** for load errors. The optional extra folder is searched first. Duplicate names can be skipped, and ViceHook manages nearby ASI files.

**Native mods** and **VISE** are separate. Disabling native mods leaves VISE active. If VISE is installed, manage its loader, plugins and scripts in its own section. Luau scripts need `vise-luau.asi`. The launcher leaves conflicting files alone.

For command-line use, `LARP_MODS_DIR` adds a search folder and `LARP_NO_MODS=1` disables native mods. Native loading is based on LarpCity.

### Ultrawide (built-in VI-Ultrawide)

In **Settings → Display**, use **Aspect ratio** to filter **Resolution** by 16:9, 16:10, 21:9, 32:9, 3:2 or 4:3. Choose **Auto** to see all 24 sizes grouped by aspect ratio, with your display's group first. **Benchmark** offers the same sizes. The launcher shows the expected Auto output and flags black bars or downsampling.

An explicit **Resolution** (or `LARP_RESOLUTION`, for example `3440x1440`) takes precedence over `uw-options.ini`. Lemonade applies the required aspect and UI fixes automatically using [VI-Ultrawide](https://github.com/outcome/VI-Ultrawide) by **outcome**, built into `lemonade.exe` without a separate `dxgi.dll`.

For native display sizing and custom FOV or HUD settings, set **Resolution** to **Auto** and enable **Ultrawide options (uw-options.ini)** (or set `LARP_ULTRAWIDE=1` without an explicit resolution). The first launch with this option enabled creates `ultrawide\uw-options.ini` beside `lemonade.exe`. Set `res_x` and `res_y` there to override the detected size, or adjust `fov_scale`, `hud_scale` and `disable_upscaling`. The option is off by default.

### Mouse and keyboard

Use **F10 → Controls** for aim sensitivity, driving, **Extra PC keys** and **Button icons**. Open **F10 → Key bindings** to remap an action. Select its key, then press a new key or mouse button. Esc cancels and Delete clears the binding.

Extra PC keys include **H** for headlights, **G** for quick throw or detonation, **X** to switch shoulders, **Ctrl** to dive and the right mouse button to aim from a vehicle without braking. Controls are adapted from `CNF-Mouse-Keyboard`, `Night6767/NativeKeyboardandMouse`, `Darner` and `larpcity/larp` (GPL-3.0-or-later).

Keep your current controller scheme. With the default keyboard bindings, use **Shift** to run, **Space** to jump or use the handbrake, **Ctrl** to crouch or lean, **N** for the horn, and **Enter** to confirm menus. For automatic repeated taps, bind **Shift** to **Auto-sprint** under **F10 → Key bindings** and choose **Tap** under **F10 → Controls → Sprint input**. To mute controller feedback, set **Vibration & Haptics Strength** to **0** in the game's controller settings.

**Partial trigger pressure** — For a minigame that needs a steady trigger, hold **U** for LT or **O** for RT. Each starts at 50%. For a single-trigger prompt, a vehicle interaction, or a minigame that doesn't detect these keys, hold **Alt** as well (the default **RightStickMouse** modifier).

| Hold | Decrease | Increase |
| --- | --- | --- |
| **U** for LT | **7** | **8** |
| **O** for RT | **9** | **0** |

Use the top row of number keys. Release the number to keep that pressure, then release **U** or **O** to let go of the trigger. You can hold both triggers at different levels. For example, to steady engine RPM, hold **Alt + O**, tap **9** or **0** until the gauge is in range, then keep holding **Alt + O**. Existing key assignments take priority. In detected two-trigger minigames, the mouse buttons also raise pressure gradually while held and lower it on release.

**Slow walk** — Walk is unbound by default. Add `Walk = LAlt` to `bindings.ini` and hold **Left Alt** while moving on foot. Set `WalkScale` to a fraction (0.1–1.0) or percentage (10%–100%) of full stick travel. The default is 0.3. Values outside the range are clamped. Vehicles, menus, minigames and the radio keep normal movement. With this example and the default `RightStickMouse = Alt`, use **Right Alt** for mouse stick control and partial triggers.

With **Keyboard vehicle controls** on, pilots use **W/S** for throttle, **Shift/Ctrl** for pitch, **Q/E** for yaw and **G** for landing gear. Throttle follows the forward and back bindings. Choose two non-conflicting pitch keys under **F10 → Key bindings → Aircraft** or **Vehicles and aircraft** in the launcher to keep those keys on throttle. If either direction has no usable key, forward and back control pitch instead.

For a classic PC flight layout, enable **Aircraft bumper yaw** under **F10 → Controls → Aircraft**. Edit the active `bindings.ini`, use **F10 → Key bindings → Aircraft**, or open **Keybinds → Vehicles and aircraft** in the launcher:

```ini
AircraftYawLeft = A
AircraftYawRight = D
AircraftPitchForward = Num8
AircraftPitchBack = Num5
AircraftRollLeft = Num4
AircraftRollRight = Num6
AircraftFire = Space
AircraftGear = G
```

Yaw, pitch and landing gear bindings apply even when **Aircraft bumper yaw** is off. The switch enables separate roll and fire bindings, the tenkeyless option and controller remapping. Save the file to reload valid changes during play. `Num4` means the numeric keypad, while `4` means the top number row; enable Num Lock for the keypad. Throttle continues to follow `MoveUp` / `MoveDown` (W/S by default), so changing those shared bindings also changes movement and ground-vehicle controls.

`AircraftRollLeft`, `AircraftRollRight`, and `AircraftFire` are unbound by default in the launcher. Roll directions accept multiple keys; `AircraftFire` accepts one key. Clear the bindings to keep the original shared roll axis and fire mapping.

Set both roll directions to usable, non-conflicting keys to replace the shared left/right movement axis **only while piloting**. A/D can then supply yaw without also banking. `AircraftFire` sends aircraft weapon fire independently of the yaw keys. On foot, in ground vehicles, as a passenger and in menus, the ordinary bindings remain active. Quick Navigation keeps its menu buttons, and manual right-stick / forced on-foot modes keep their existing behavior.

With **NativeActions** enabled on supported retail build 1.0.2.1, yaw uses dedicated native flight inputs once both directions are connected. Holding the yaw key then no longer sends the virtual X/B buttons shared with phone actions; the explicit cancel binding still works. Until those routes are available, or with native actions disabled, yaw keeps the virtual-pad fallback and can still overlap phone actions.

Leaving the optional roll/fire bindings unassigned preserves the shared roll axis and fire fallback. An incomplete or conflicting roll pair falls back to the shared movement axis. Existing files and the default layout are not rewritten. Keyboard driving must be enabled; some aircraft do not have weapons or retractable landing gear.

**Other shortcuts** · `F5` temporarily use on-foot controls · `F6` lock or unlock the cursor · `F7` switch views · `F8` cycle vehicle camera auto-center · `[` / `]` adjust aim sensitivity · `Alt+Enter` toggle borderless fullscreen.

**Classic PC flight layout on controllers** — Enable **Aircraft bumper yaw** in **F10 → Controls** or the launcher's **Keybinds → Vehicles and aircraft**. It is off by default. With **Extra PC keys** enabled and both native yaw routes connected on supported build 1.0.2.1, Xbox **LB/RB** or DualSense **L1/R1** turn the nose. Hold **X** or **Square** for the weapon wheel, and release to close it. **A** or **Cross** fires and confirms. **B** or **Circle** keeps its usual cancel action. Drone races keep the default controls. For a keyboard without a number pad, also enable **Aircraft tenkeyless** to use the keyboard look keys for pitch and roll.

### Photo mode export

Use the game's capture action in photo mode to save a full-size SDR PNG. The file is in the `screenshots` folder under Lemonade's active data directory. Run `lemonade.exe config` to see the directory, or set `LARP_DATA_DIR` to choose it. HDR10 captures are converted to SDR for the PNG.

### Effects

Find these settings under **Settings → Graphics → Effects** in the launcher and **F10 → Graphics → Effects** in game. You can also edit `settings.ini`.

- **Motion blur** (`motion_blur`) blurs camera and object movement.
- **Depth of field** (`depth_of_field` / `LARP_DEPTH_OF_FIELD=0`) keeps everything in focus when off.
- **Colour filter** (`color_filter` in `[picture]`) reduces the yellow cast in the rendered picture. **F10 → Graphics → Effects** and the launcher offer 0% (default, unchanged), 25%, 50%, 75% and 100% (strongest correction). `LARP_COLOR_FILTER=0..100` overrides the saved choice. Changes take effect live without rebuilding game shaders. The filter also affects UI drawn into the scene. Separately drawn UI stays unchanged.
- **Vignette** (`vignette` / `LARP_VIGNETTE=0`) darkens the corners. Turning it off rebuilds about 13 shaders at the next launch.
- **Aim and speed vignette** (`aim_vignette` / `LARP_AIM_VIGNETTE=0`) darkens the corners and changes exposure while aiming or driving fast. Requires version 1.0.2.1.
- **Dark screen edges** (`dark_edges` / `LARP_DARK_EDGES=0`) darkens the borders. Turn it back on if you see blocky edges.
- **Heat haze** (`heat_haze` / `LARP_HEAT_HAZE=0`) adds a shimmer above hot surfaces. Turning it off leaves the sky and atmosphere intact.

The five effects below **Motion blur** are experimental and default to **On**.

## Performance

Measured on **AMD Ryzen 7 5700X (8C/16T Zen 3, `-C target-cpu=znver3`)** + **NVIDIA GeForce RTX 3060 12 GB (Ampere GA106, `BAR1 = 16,384 MiB` Resizable BAR)** + **32 GB DDR4**, **Windows 11 Pro Build 26200**, **1920×1080**, Hardware Ray Tracing ON, `--card-budget 10240`, warm caches (`launcher.log` telemetry):

### Measured Ryzen 7 5700X + RTX 3060 12 GB Telemetry Progression

| Run Configuration | Base FPS (`launcher.log`) | Hitches (> 65 ms) | CPU / GPU Timing & Memory Highlights |
| :--- | ---: | ---: | :--- |
| **Pre-ReBAR Baseline** (`Series X`, 10k–11k draws) | `10.4–11.7 fps` (`85–96 ms`) | `371` | `9–18.5 ms` GPU waits on `256 MiB` BAR1 |
| **Post-ReBAR Enabled** (`Series X`, 10k–11k draws) | **`19.4–23.0 fps`** (`43.6–51.7 ms`) | **`68`** *(5.5× fewer)* | ~**2× FPS** vs Pre-ReBAR; `8,520 MiB` VRAM / `10,240 MiB` budget, `0` pipeline misses |
| **ReBAR + `LARP_HEAP_DIRECT` + `DetilePool`** (`Series S`, 52 min, VSync ON + MFG 2×/3×) | **`26.9` avg** / `26.4` med / **`30.1` P90** *(~60 FPS w/ MFG)* | `4,098` *(52.4% VSync `present_ms`)* | `7,843 MiB` peak VRAM, `0` crashes / PSO stalls / residency stalls, `~27.5 MB/frame` (`55.6%` direct in-place VRAM writes) |
| **Tuned Clean Config (`Series S`, 18 min, `Quality`, `frame_warp=off`, `Auto-INT8` Mixed, `vsync=false`, `allowTearing=true`, MFG 2×)** | **`29.7–43.9 fps`** *(tail, up to **110 FPS** w/ MFG)* | **`200`** *(20× fewer vs VSync ON)* | `6.0–9.2 ms` CPU prep, **`0.0 ms` GPU wait** (`2,694–4,016` draws/frame), measured even while PGO instrumentation was active |

> **Key takeaway on RTX 3060 12 GB (`Series S`):** With Resizable BAR (`16,384 MiB` BAR1), `LARP_HEAP_DIRECT` enabled by default, and `--card-budget 10240`, GPU wait time is **`0.0 ms`** (`0.07%` of hitches) and peak VRAM stays around **`7,843 MiB`** with over `2.3 GiB` of free headroom. Removing VSync stalls (`vsync = false`, `allowTearing = true`) cuts logged hitches by **95%** and boosts Series S smoothness dramatically.

### Offline shader prewarming

To pre-translate shaders into the active `LARP_CACHE_DIR\shaders` cache before launching (also integrated into the GUI launcher):

```powershell
.\lemonade.exe prepare-shaders 'F:\Games\Xbox Series Title' --pipelines
```

Choose **Settings → Advanced → Shader preparation**. **Full** is the launcher default. **Balanced** prepares compute shaders and graphics shaders used in previous draws. **Fast** translates shaders without preparing pipelines. On the command line, use `--prepare-mode full`, `--prepare-mode balanced` or `--prepare-mode fast`. The CLI defaults to Fast. The existing `--pipelines` flag selects Full and cannot be combined with `--prepare-mode`.

## Diagnosing long frames

For a repeatable GPU crash, enable **Settings → Advanced → GPU crash diagnostics** before launching again. This adds diagnostic overhead. Turn it off after collecting the log. Command-line users can set `LARP_D3D12_DRED=hw` for hardware breadcrumbs on supported devices.

Keep the shader cache when updating. Upgrading to v0.7.7 requires one shader rebuild. Future updates can reuse unchanged translations when your GPU profile and settings match the verified shader table. The first launch can take longer while Lemonade refreshes the pipeline manifest. It loads previously used pipelines and shadow casters while there is enough free RAM and Windows commit space.

The log reports frame intervals of 65 ms or more after startup. Search for `hitch: frame interval` and `DLSS frame generation: paused`. Times are in milliseconds. The preparation, wait and presentation counters can overlap, so adding them can overstate the delay.

Each hitch report shows the time and volume of data copied from the game's memory during preparation (`copies_ms`, `copies_mb`). `copyback_ms` measures time spent comparing and copying results back, and `copyback_mb` counts the data that changed. Both pairs measure activity between consecutive presents. Worker activity can cross frame boundaries, so compare several reports from the same view before attributing a slowdown to copying or streaming.

Optional environment variables for troubleshooting are listed below. Restart the game after changing one.

| Variable | Effect |
| --- | --- |
| `LARP_HITCH_MS=100` | Log frames of 100 ms or longer. Set to `0` to disable these reports. |
| `LARP_LOG_HITCH_DETAIL=1` | Add a `submission detail for long frame` line to each hitch report. The three parts of `prep_ms` cover initial uploads and write tracking (`prep_setup_ms`), list refreshes and snapshots (`prep_refresh_ms`), then remaining uploads and finalization (`prep_send_ms`). `submit_lock_ms` measures acquiring the submission lock. `async_submit_ms` covers CPU work after preparation through the asynchronous queue call. `sync_submit_ms` and `relay_wait_ms` separate synchronous CPU time from relay waits. The top relay reason ranks accumulated time. Work can overlap and cross frame boundaries. |
| `LARP_HOST_RAM_FLOOR_MB=768` | Skip new optional GPU copies when free system memory drops below 768 MiB. Off by default. Host copies may take more memory and run slower. |
| `LARP_THIN_PRIORITY=normal` | Restore the previous translator thread priority and Windows power policy. |
| `LARP_THIN_PRIORITY=normal-unthrottled` | Keep translator threads at normal priority while requesting the same Windows power policy as the default demand mode. Use this to test priority inheritance separately from power throttling. |
| `LARP_REFLEX_CPU_SLEEP=always` | Let Reflex delay every game tick when it runs directly through the NVIDIA driver. By default (`auto`), Lemonade skips that delay and pauses the driver's low latency mode while the processor limits the frame rate and the driver reports idle GPU time, and restores both when the GPU becomes the limit or the driver gives no report. `never` also skips it when the GPU is the limit. Frame generation keeps the delay in every mode. Has no effect when Reflex runs through Streamline. See [which Reflex setting applies](#which-reflex-setting-applies). |
| `LARP_BG_ECORES=0` | Disable background efficiency-core placement on hybrid CPUs. |
| `LARP_ADAPTIVE_MIP_LIMITS=1` | Experimental. Allow up to four times as many texture requests per frame after two slow frames. Keeps the game's page budget and returns to normal under RAM or VRAM pressure. Off by default. |
| `LARP_IN_WORLD_PIPELINE_WORKERS=2` | Limit pipeline workers after startup to two, capped by the startup worker count. |
| `LARP_LAZY_PIPELINES=1` | Skip replay of the full pipeline list. Compute, bake, cull and previously used graphics pipelines still load at startup. Leave Lazy Pipeline Compilation off for the smoothest first visit to a scene. |
| `LARP_PIPELINE_BANNER=startup` | Show compilation progress only during startup. The launcher's hide option still takes precedence. |
| `LARP_KEEP_GRAPHICS_PIPELINES=base` | Keep extra base pipelines in RAM. `all` adds quad variants. Both can increase startup time and memory use. Extra retention stops below 4 GiB of physical or commit headroom. Leave unset for selective preloading. |
| `LARP_RR_PREWARM_SR=0` | Skip early creation of the fallback upscaler on high-memory GPUs. |
| `LARP_DLSS_KEEP_SR=1` | Keep Super Resolution resident alongside Ray Reconstruction on all GPUs. By default, idle Super Resolution is released after 3 s of clean Ray Reconstruction to avoid duplicate VRAM use, with a bounded 60 s to 10 min hold backoff if the game alternates rapidly (shortened under severe VRAM pressure). Set `=0` to always release on any GPU. |

### Which Reflex setting applies

Before each game tick, the first rule that matches decides whether Reflex may delay it. Frame markers continue whenever Reflex is on.

1. **Reflex is off:** there is no delay and there are no markers. DLSS Frame Generation turns Reflex on when it is set to off. XeSS Frame Generation pauses Reflex unless `LARP_REFLEX_WITH_XEFG=1` is set.
2. **Reflex runs through Streamline:** the log shows `Reflex: through Streamline`. `LARP_REFLEX_CPU_SLEEP` has no effect.
   1. `LARP_SL_REFLEX_SLEEP=1` always allows the delay and `LARP_SL_REFLEX_SLEEP=0` always skips it.
   2. A frame limit set by `LARP_SL_REFLEX_LIMIT` keeps the delay.
   3. The delay is skipped while DLSS Frame Generation runs with MFG Unlocker or DLSS INT8. It stays on in all other cases, including native DLSS Frame Generation.
3. **Reflex runs directly through the NVIDIA driver:** frame generation that is requested or running keeps the delay, whatever `LARP_REFLEX_CPU_SLEEP` says. Otherwise `always`, `never` or `auto` decides. `LARP_SL_REFLEX_SLEEP` and `LARP_SL_REFLEX_LIMIT` have no effect.

Scheduling, pipeline retention and long-frame diagnostics incorporate work from [recompdev/Tequila v0.1.0](https://github.com/recompdev/tequila/tree/b1bafc74a939a183e36f98b175cb277c15a50b1f) under the GNU GPL.

## Build from source

Install Rust via rustup, Visual Studio Build Tools with the C++ x64 workload and Windows SDK, and an x64 DirectX Shader Compiler. This checkout specifies its Rust toolchain in `rust-toolchain.toml`. Set `DXC` to select a specific compiler. The launcher also needs Node.js 24, pnpm 11 and WebView2. Install NSIS for the Windows installer.

Run checks from the repository root in PowerShell. The launcher check installs the locked dependencies and builds the web UI before compiling the Tauri tests. These checks do not require game files.

```powershell
.\scripts\check.ps1                   # Runtime and launcher
.\scripts\check.ps1 -Scope Runtime    # Runtime only
.\scripts\check.ps1 -Scope Launcher   # Launcher only
.\scripts\tests\build-release.ps1     # Temporary packaging fixtures
```

Keep `shader-replace` beside `lemonade.exe` when moving a build. If you use a custom Cargo target directory, build with that directory selected to stage the matching shaders. You can also point `LARP_SHADER_REPLACE` to an existing compiled shader folder.

Keep Cargo build outputs separate for each checkout. Sharing a target directory between checkouts can reuse stale binaries. Cargo's registry cache can still be shared. Replacement shaders compile with up to four DXC workers. Use `cargo build -j 1` to compile them serially.

You can also build the bundled cheat menu independently:

```powershell
cargo build --manifest-path mods\lemonade\Cargo.toml --release
```

To package a clean checkout, run the release script. For a local test build with uncommitted changes, pass `-AllowDirty`.

```powershell
.\scripts\build-release.ps1
```

The script builds `lemonade.exe` with `-C target-cpu=x86-64-v3` and bundles it with `lemonade-launcher.exe`, `mods\lemonade.dll`, and the replacement shaders. It writes the portable folder, ZIP, installer and checksums under `dist\`. Use `-SkipInstaller` for a portable build. This also removes any previous installer from `dist\`. Use `-TargetDir` for a dedicated Cargo output directory or `-SkipBuild` to repackage an existing compatible release build. Extract the resulting ZIP outside the checkout and follow the quick start.

## License and credits

Lemonade Launcher is licensed under **GPL-3.0-or-later**. Third-party source retains its upstream notices. Publish each binary release alongside equivalent access to the complete corresponding source for that exact build at no additional charge, including its build scripts, shader sources, and launcher sources when applicable. See [LICENSE](LICENSE) and [GPLv3 section 6](https://www.gnu.org/licenses/gpl-3.0.html#section6).

- **Lemonade Cheat Menu**, standalone ASI/DLL mod repository: [pLexiiCoGrapher/Lemonade-Menu](https://github.com/pLexiiCoGrapher/Lemonade-Menu).

- **VIctory**, by Marvisak and contributors, provides the original Xbox Series compatibility layer. [VIctory](https://github.com/Marvisak/VIctory).
- **XCL**, by ivall and contributors, served as a reference for title behavior. The resulting fixes were written in VIctory's code. [XCL](https://github.com/ivall/xcl).
- **[@frizzynero](https://github.com/nerofrizzy)** (GitHub nerofrizzy) contributed the ideas and implementation behind the shader cache write fallback and opt-in sun-shadow tile packing adapted from [Whiskey v0.1.1](https://github.com/nerofrizzy/Whiskey/releases/tag/v0.1.1).
- **oVolkra** corrected the layout of 3D texture mip levels across depth blocks ([LarpCity](https://github.com/larpcity/larp/pull/4123)).
- **wh0am-i** contributed the design for retaining warm pipeline lists across configurations.
- **borxR** contributed save read size checks.
- **YCX81** contributed launcher diagnostics for fatal missing imports.
- **CreativeNa** reported a compiler compatibility problem in two replacement shaders.
- **VGLALALA** identified five pixel shaders for the optional Radeon discard workaround.
- **[joshdude/PengVIn](https://git.gtahub.st/joshdude/PengVIn)** (GPL-3.0-or-later) provided the basis for Linux PCIe and Resizable BAR diagnostics, log search that ignores ANSI escape sequences, and the sharded texture layout cache.
- **[larp-more-better](https://github.com/larp-more-better/larp-more-better)** (GPL-3.0-or-later): **EmanuelErnesto** provided single-pass mip-0 detiling and direct plain-file DirectStorage reads (larp-more-better PR #219).
- **[geektechniquestudios](https://github.com/larpcity/larp/pull/2998)** and **rinsrevenge** developed and ported the fog tile bounds fix.
- **Darner**, by TrustNo1 and contributors, provided mouse and keyboard bindings, 1:1 mouse look, map and menu hooks, and post-processing shader/hook strips (`depth_of_field`, `vignette`, `aim_vignette`, `dark_edges`, originally by way of VIda and ZiZc3's VI-Patch) ported from `v2026.12.04.01`. Darner also provided the benchmark baseline. [Darner](https://git.gtahub.st/TrustNo1/Darner).
- **larp (CNF build)** and its contributors provided the direct source base for this fork. [CNF-larp-GTA-6](https://github.com/roystonfernz21/CNF-larp-GTA-6).
- **Community Enhanced larp** (`gamingwithhomie/larp`) and its contributors provided several ported correctness, stability, performance, and screen-effect toggles (save recovery, indirect-record validation, BC7 dictionary decoding, GPU buffer sync/readback, `Wait32BitValueX` mask, Chapter 1 hang fix, upload deduplication, VRAM/RT/query optimizations, and PR #591 screen-effect wiring). [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp).
- **VI-Ultrawide**, by outcome, provides ultrawide and any-resolution support with a scaled HUD (v0.1.9, built in as `crates/larp-ultrawide`). [outcome/VI-Ultrawide](https://github.com/outcome/VI-Ultrawide).
- **Universal MFG-Unlocker** (`dashdogy/MFG-Unlocker`), downloaded on demand with pinned SHA-256 verification by the launcher and `scripts/get-runtimes.ps1`, unlocks native Streamline DLSS Frame Generation on RTX 20/30/40 GPUs. [dashdogy/MFG-Unlocker](https://github.com/dashdogy/MFG-Unlocker).
- **OceanDrive**, by SpaYco and contributors (GPL-3.0), provided async depth-tested geometry / depth-only / shadow / quad-mask PSO compilation, slow PSO stall diagnostics, Series S native TAAU upscaler fallback, and automatic NVIDIA shader-heap profile setup. [OceanDrive](https://oceanport.site/SpaYco/OceanDrive).
- **Upstream `larpcity/larp`** contributors (GPL-3.0-or-later) provided dozens of ported CPU/GPU/DXR/shader/correctness improvements integrated across `v0.3.0`–`v0.4.0` (including `#930`, `#1017`, `#1092`, `#1127`, `#1140`, `#1400`, `#1403`, `#1418`, `#1432`, `#1436`, `#1437`, `#1444`, `#1447`, `#1459`, `#1465`, `#1477`, `#1526`, `#1549`, `#1585`, `#1640`, `#1679`, `#1684`, `#1700`, `#1712`, `#1713`, `#1716`, `#1717`, `#1719`, `#1735`, `#1755`, `#1769`, `#1774`, `#1818`, `#1820`, `#1837`, `#1860`, `#1864`, `#1874`, `#1965`, `#2458`, `#3096`, `#3121`, `#3145`, `#3251`, `#3531`). [larpcity/larp](https://github.com/larpcity/larp).
- **GIMZZY** (`GimzzyLarpSrcV3.0.0`, GPL-3.0-or-later) provided the audio crackling fix suite (MMCSS `"Pro Audio"` + `THREAD_PRIORITY_TIME_CRITICAL`, x86_64 MXCSR FTZ+DAZ denormal flushing, 60 ms XMA decoded-ahead lead buffer, pooled XMA/Opus buffers, non-blocking refill, 50 ms dry-hold), RAM/VRAM leak & settle-hitch cures (`drivercache` NVIDIA DXCache working-set trimmer, `sweepfree`, `cardwait`, placed-view shape ring & descriptor normalization), GPU overlap/RT improvements (`sendprep`, `placeline`, `cullfirst`, `LARP_RT_FAST_TRACE`), and `larp-shader` passes (`meshexact`, `interphigh`, `f16native`).
- **DropItLikeItsHot** (`RicerBoy/DropItLikeItsHot`, GPL-3.0-or-later), **MiniXS** (`Androtim/MiniXS`, GPL-3.0-or-later), and **Boxon** (`CaullenOmdahl/Boxon`, GPL-3.0-or-later) provided `LARP_FILLED_LEVELS` (`#764`), the `descriptor::remake` / `with_host_or_pending` fixes (`#469`/`#471`), 64-way address-striped `watch.rs` + 4 KiB dirty tracking + 2 MiB `cold_skip` + hybrid `frame.rs` spin-sleep + dynamic MMCSS `"Games"` worker boost (`MiniXS #482`).
