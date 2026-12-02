# Architecture

> **EctoPad is paused until further notice** (since 20 November 2026). There
> are no builds, downloads or support. This page is kept as a record; see the
> [README](../README.md).

Last updated: 2026-08-12

## Current Metaforce architecture (pinned `621ee0f`)

```
Metaforce Runtime (game reimplementation)
   │
   ├── aurora::core / aurora::gx / aurora::pad / aurora::si / aurora::vi / aurora::mtx
   │        (Aurora compatibility layer, SDL3-based)
   │
   ├── GX compatibility layer (aurora::gx) → WebGPU (Dawn)
   │        backends: Apple → Metal; Windows → D3D12/D3D11/Vulkan; Linux → Vulkan/GL; Android → Vulkan/GLES
   │
   ├── musyx (GameCube audio reimplementation)
   ├── nod (disc image reading)
   ├── kabufuda (memory card / CARD)
   ├── zeus (SIMD math), spdlog (logging), libjpeg-turbo (JPEG), fixNES/jbus
   └── SDL3 (app shell, windowing, input, audio device)
```

Key findings (all verified in the cloned tree, 2026-08-11):

1. **Graphics moved into Aurora.** The old direct Dawn integration is gone.
   `Runtime/Graphics/CGX.cpp` calls the GX API provided by `aurora::gx`
   (`GXSetLineWidth`, `GXClearVtxDesc`, …). Aurora implements GX on WebGPU/Dawn.
2. **Dawn backends on Apple are Metal-only.** `AuroraDawnProvider.cmake` sets
   `DAWN_ENABLE_METAL ON` and D3D12/D3D11/Vulkan/GL off on `APPLE`. This is the
   `Metaforce → Aurora (GX) → Dawn → Metal` path the project requires.
3. **The operative Dawn pin** in Metaforce's Aurora `5143394` is
   `v20260603.191052`, and **prebuilt packages exist for `darwin-arm64` and `ios-arm64`**,
   so neither Gate 1 nor Gate 2 needs a Dawn source build by default
   (`AURORA_DAWN_PROVIDER=package`).
4. **App layer is SDL3** (aurora::main): windowing, input, audio on Windows, Linux,
   macOS, iOS, tvOS, Android. Aurora documents iOS/tvOS support.
5. **`ios.toolchain.cmake`** is the leetal/ios-cmake toolchain (BSD-3). Preset
   `ios-default` uses `PLATFORM=OS64`, `DEPLOYMENT_TARGET=14.0`, bitcode off.
6. **Platform app shells:** `Runtime/platforms/{macos,ios,tvos,win,freedesktop}`
   with Info.plist templates and icons. Upstream CI produces `Metaforce.app` for
   macOS and iOS.
7. **Input abstraction:** Retro-style `Runtime/Input` + aurora PAD layer over
   `SDL_Gamepad`; GameCube controller semantics (see IMPLEMENTATION_PLAN for the
   Prime-native control design work).
   - **Keyboard/mouse (local patch):** upstream disabled the kbm path
     (`#if 0` in `CInputGenerator::Update`; the kbm `CFinalInput` constructor was
     unfinished). We implemented it: CMain sources SDL key/mouse/text events into
     `CKeyboardMouseControllerData` (`g_kbmData`), and `CInputGenerator` pushes a
     kbm `CFinalInput` (WASD/IJKL sticks, J/K/I/U/H/Q/E buttons, Enter=Start,
     arrows=D-pad) whenever no gamepad is connected. Mapping constants live in
     `CFinalInput.cpp`; easy to remap for the Prime-native control design.
8. **Saves:** `CMemoryCardSys*` uses CARD-compatible kabufuda storage. macOS
   save/reload and mobile save-preserving game-data removal/reimport are proven.
9. **Android exists in-tree** (`android/` dir, presets) but is not our target; we
   reuse its toolchain patterns where useful and do not assume its assumptions
   hold on iOS.
10. **Audio is restored locally:** Metaforce drives amuse SFX/sequencing and
    streamed DSP/MIDI into Aurora's SDL3 output through soxr voice resampling.
    The producer measures converted output-ready depth and tops a 120 ms reserve
    independently of render FPS. Physical routes/interruptions still need proof.
11. **Disc access is Rust-backed:** nod (Rust, via corrosion + nod-ffi) reads the
    ISO; the iOS build targets `aarch64-apple-ios` (rustup target added
    2026-08-11).
12. **Mobile presentation is SunPad-owned:** unchanged UIKit overlay/settings/
    mixer/mapping sources sit above SDL's UIKit/Metal hierarchy through a thin
    `OverlayBridge.mm`. iOS desktop ImGui presentation is suppressed. The bridge
    also delegates private atomic game-data import, diagnostics, and display
    settings while keeping SunPad UI source unchanged.

## Target Apple rendering path

`Metaforce → aurora::gx (GX on WebGPU) → Dawn → Metal`

Confirm empirically on macOS (Gate 1) and iOS device (Gate 2); see
[TESTING.md](TESTING.md) and diagnostics work in [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md).

## Non-goals / explicit decisions

- No Dolphin/RetroArch-style emulator frontend wrapping the game.
- No transplant of SunPad's DolRecomp/static-recompilation architecture; SunPad
  informs the Apple app shell, UX, packaging, input, diagnostics, game-data
  handling, testing discipline, and release boundaries only.
- PrimeDecomp/prime is a research/accuracy reference, not a build dependency.

## Reproducible and game-data-free

```mermaid
flowchart LR
    A["EctoPad patch records"] --> B["Pinned Metaforce and dependencies"]
    B --> C["Native Apple app"]
    D["Your supported disc image"] --> E["Private on-device validation"]
    C --> F["EctoPad runtime"]
    E --> F
    F --> G["Local gameplay and saves"]
```

`ref/`, build outputs, disc images, extracted material, saves, logs, and signing
assets are ignored. [`scripts/audit-ios-package.sh`](../scripts/audit-ios-package.sh)
rejects game data, private artifacts, credentials, and signing material from the
local unsigned validation package. Passing that audit proves package hygiene,
not permission to distribute the binary. Generated IPAs and checksums remain
ignored until the release gates in
[`docs/RELEASE_COMPLIANCE.md`](RELEASE_COMPLIANCE.md) are complete.

## Project map

| Path | Purpose |
|---|---|
| [`patches/`](../patches/) | Ordered EctoPad changes and rejected-experiment records for the pinned upstream trees |
| [`scripts/package-ios.sh`](../scripts/package-ios.sh) | Deterministic unsigned local validation package |
| [`scripts/audit-ios-package.sh`](../scripts/audit-ios-package.sh) | Game-data, signing-material, and package-hygiene audit |
| [`assets/app-icon/`](../assets/app-icon/) | Original EctoPad icon master, Apple-size derivatives, and provenance |
| [`scripts/sync-app-icon.sh`](../scripts/sync-app-icon.sh) | Sync the tracked EctoPad icon into the ignored Metaforce build tree |
| [`scripts/build-macos.sh`](../scripts/build-macos.sh) | Build and verify the native arm64 `EctoPad.app`, its icon, and controller regression target |
| [`scripts/run-macos.sh`](../scripts/run-macos.sh) | Validate a private supported disc image and launch EctoPad fullscreen |
| [`docs/BUILDING.md`](BUILDING.md) | Complete build, signing, Simulator, and installation procedure |
| [`docs/GAME_DATA.md`](GAME_DATA.md) | Supported revision, hashes, and private import design |
| [`docs/TECH-DEBT.md`](TECH-DEBT.md) | Current physical iPhone/iPad defect queue |
| [`docs/TESTING.md`](TESTING.md) | Evidence ledger and remaining acceptance checks |
| [`docs/ARCHITECTURE.md`](ARCHITECTURE.md) | Metaforce, Aurora, Dawn, Metal, input, audio, and storage architecture |
| [`docs/RELEASE_COMPLIANCE.md`](RELEASE_COMPLIANCE.md) | Public-binary blockers and the exact republication gate |
| [`docs/LEGAL_AND_PROVENANCE.md`](LEGAL_AND_PROVENANCE.md) | Redistribution and provenance boundary |
| [`THIRD_PARTY_NOTICES.md`](../THIRD_PARTY_NOTICES.md) | Dependency licenses and notices |
| [`artifacts/README.md`](../artifacts/README.md) | Why no public IPA is currently tracked |
| [`scripts/check-release-boundary.sh`](../scripts/check-release-boundary.sh) | Reject accidentally tracked IPAs, checksums, or README download links |
| `ref/` | Ignored local source/game-data workspace; never published by this repository |
