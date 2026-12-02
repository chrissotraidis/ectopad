# EctoPad player guide

> **EctoPad is paused until further notice.** There are no builds, downloads or
> support. This page records EctoPad as it was when it was last built (0.1.4,
> November 2026). See the [README](../README.md).

## What EctoPad adds

At the pinned public upstream revisions used by this project, the iOS build
expected `game.iso` to be placed manually in app storage and did not include
EctoPad's mobile layer:

- SunPad-derived on-screen controls, layout editing, and touch settings;
- Files-based game-data import, validation, and private activation;
- native display, controller, save, and diagnostic interfaces;
- automatic iOS memory-card provisioning and save-preserving updates;
- lifecycle, secondary-scene, resume, and controller-reconnect fixes; and
- reproducible packaging, diagnostics, and physical-device validation.

EctoPad was created to add a complete, touch-ready experience on top of the
existing iOS target.

## Project scope

Metaforce remains the engine, and Aurora remains the rendering and platform
foundation. EctoPad does not claim authorship of either project or of the
original iOS target. Its scope is the downstream mobile integration,
device-specific fixes, and validation documented here.

EctoPad has sustained native gameplay on the physical iPhone and iPad devices
recorded in this repository. That is the basis for describing the tested build
as stable. It does not mean bug-free operation, full-game validation, or
universal stability across every device. The remaining visual, audio,
lifecycle, and gameplay defects are documented under
[Known limitations](#known-limitations).

This is **not** a Dolphin or RetroArch frontend, an official Nintendo product,
or a general GameCube emulator. It requires a user-supplied, legally obtained
**Metroid Prime (USA, Rev 2)** disc image. No game, disc image, extracted asset,
save, key, or signing material is included in this repository.

## Project status

| Option | Status | Details |
|---|---|---|
| Physical iPhone/iPad development build | **Playable release baseline with known visual defects** | EctoPad 0.1.4 builds, signs, installs in place, reaches gameplay, and preserves existing game data, saves, and settings. The first-door and black-geometry defects below are confirmed on both device classes. |
| HDMI external display | **Working** | Physical HDMI output has been tested successfully with the current iPad build. |
| Local iPhone/iPad build | **Only with your own sources** | EctoPad's source mirrors are private while it is paused. With your own copies of the pinned commits, `scripts/bootstrap-workspace.sh` and `scripts/build-padmint-ios.sh` still work (see [Building from source](BUILDING.md#building-from-your-own-source-copies)). |
| iOS Simulator | **Engineering path available** | Useful for build, UI, import, and regression work; it does not replace physical-device audio, controller, thermal, or accessory testing. |
| Apple Silicon macOS | **Playable development build** | The native `EctoPad.app` launches directly into the complete EctoPad/Metaforce runtime. Metal rendering, audio, existing memory-card loading, mouse/keyboard gameplay, visor switching, menus, and clean shutdown were accepted in a 59% Chozo Ruins save on 2026-08-17. |
| Public IPA | **Not available** | EctoPad is paused; no IPA or Mac app is distributed. |
| PadMint | **Paused** | PadMint lists EctoPad as paused and offers no build. |
| TestFlight / App Store | **Not available** | No Apple-hosted distribution or App Store review has been completed. |

The 0.1.4 source/device build was the last tested build. It is
substantially playable, including the opening Frigate sections, native settings
menu, render scaling, aspect-ratio selection, FPS counter, touch movement, and
basic controller gameplay. That release decision does not mean the confirmed
visual defects below are fixed or physically accepted.

The 2026-09-02 iPad menu correction is physically accepted. The persistent
white `•••` button now keeps its circular appearance through menu dismissal and
foreground recovery. Its first level is intentionally short: **Display**,
**Show FPS Counter**, **Controls**, **Game Data & Saves**, and
**Report a Problem**.

### Known limitations

- **P0 — selective black world geometry:** on both physical iPhone and iPad,
  individual walls, beams, debris, and large silhouettes can render completely
  or nearly black while the HUD, arm cannon, lights, screens, and door shields
  remain visible. The iPhone report also describes distance-dependent
  focus/sharpness changes. Logs show no Dawn/Metal failure and do not yet record
  the failing draw, material, texture/sampler, mip/LOD, or pipeline identity.
- **P0 — first tutorial door:** shooting it plays the sound and removes
  collision, so Samus can walk through, but the panels remain visibly closed.
  iPhone and iPad traces show the authored animation and CPU pose completing;
  ordinary doors using the same assets open normally. This is a special
  presentation-path defect, not a generic door-state failure.
- A brief audio aberration can occur during the frontend-to-opening-cinematic
  transition. Extended audio-route and interruption testing remains open.
- An earlier session ended near a Morph Ball transition and has not reproduced
  consistently. Later-area and long-session stability still need broader play.
- A complete physical-iPad save-station save, terminate, relaunch, and load
  acceptance cycle remains to be recorded.
- The private Files importer is implemented and Simulator-tested, but selecting
  and importing a fresh disc image through Files still needs physical-device
  acceptance.

The prioritized defect list and dated evidence live in
[`docs/TECH-DEBT.md`](TECH-DEBT.md),
[`docs/KNOWN_ISSUES.md`](KNOWN_ISSUES.md), and
[`docs/TESTING.md`](TESTING.md).

### Reporting a useful visual defect

EctoPad is paused, so reports are not being worked on. For the record, this is
how the diagnostics were meant to be used:

Open `••• → Report a Problem` immediately after the problem. Export the
diagnostic log and attach it to the linked GitHub report. Include the Apple
device and OS version, approximate time, room, render scale/aspect mode, whether the app recently
resumed from the background, and a screenshot or short video showing the exact
surface. For focus/sharpness changes, hold the camera direction fixed and record
a slow approach to the surface. Never attach the disc image, memory-card files,
saves, or signing material.

## What is included

| Area | Current implementation |
|---|---|
| Rendering | Metaforce → Aurora GX compatibility layer → Dawn/WebGPU → Metal |
| Mobile interface | SunPad-derived native UIKit overlay and `•••` settings menu |
| Display settings | Native, 2×, 3×, and 4× render scales; original, widescreen, and surface-fill aspect modes; optional FPS counter |
| Input | Touch controls, SDL game controllers, and desktop keyboard/mouse support |
| Saves | Automatically provisioned Slot A and Slot B GameCube memory-card images |
| Game data | Files-based import with exact revision validation, private staging, and atomic activation |
| Diagnostics | Persistent rotating runtime log plus **Report a Problem**, with redacted-log export and a direct GitHub issue link |
| Audio | Metaforce/amuse game audio through SDL3 and the Apple audio session |

## Supported game

| Game | Revision | Status |
|---|---|---|
| **Metroid Prime** | USA / NTSC-U, Rev 2 (`GM8E01`) | Supported target |
| Other regions or revisions | Any other disc ID or revision | Not currently supported |
| Other GameCube games | Any | Not supported; EctoPad is not a general emulator |

The supported raw ISO/GCM is 1,459,978,240 bytes and has SHA-1
`1a737910b55b59c6ad91be9e3e3c43517fd52efb`. See
[`docs/GAME_DATA.md`](GAME_DATA.md) for the complete validation record and
accepted data flow. EctoPad never downloads game data.

## First launch and game data

EctoPad keeps the disc image, saves, settings, and diagnostics inside its
private app container.

1. Build, sign, install, and launch EctoPad.
2. Open the persistent `•••` menu.
3. Choose **Game Data & Saves**.
4. Select your legally obtained Metroid Prime USA Rev 2 ISO/GCM through Files,
   or place it in EctoPad's Files-visible folder and choose the folder import.
5. Leave EctoPad open while it validates and privately activates the image.
6. Press the on-screen **START** button or Start on a connected controller.

Import uses a same-directory staging file, validates the expected game ID and
SHA-1, and atomically replaces only the active `game.iso`. Removing or
reimporting game data does not intentionally remove memory cards, settings, or
logs.

## Controls

EctoPad provides a landscape touch layout designed around the original
GameCube controls:

- **Left stick:** move Samus.
- **D-pad:** select visors.
- **C-stick:** select beams, matching the original game; it is not a modern
  free-look stick.
- **A / B / X / Y / Z:** beam fire, jump, Morph Ball, missiles, and map/game
  actions according to the original Prime mapping.
- **L:** lock on. **R:** free-look/aim behavior used by the original game.
- **L/R touch latch:** hold either shoulder for 0.5 seconds to latch it; tap it
  again to release. The control changes color and provides haptic feedback.
- **START:** pause or advance the frontend.
- **`•••`:** open **Display** (render resolution and aspect ratio), the
  independent FPS toggle, **Controls** (controller mapping and touch settings),
  **Game Data & Saves**, and **Report a Problem** without leaving the game.

Touch opacity, overall size, individual control size and position, and
hide-on-controller behavior are adjustable. Controller button remapping is
available from the native menu. Basic gameplay with a physical controller has
been exercised on Apple mobile hardware. The macOS SDL gamepad path and
reconnect policy have deterministic coverage, but physical Mac controller
models, rumble, and a wider controller matrix remain acceptance work.

On macOS, EctoPad adds a desktop-native layer without changing the touch or
controller defaults used on iPhone and iPad. WASD provides movement, the mouse
turns the camera, right click holds free-look for vertical aiming, Shift holds
lock-on, and Q/E/Z/X select
Combat/Scan/Thermal/X-Ray visors. See the complete table under
[macOS (Apple Silicon)](#mac-keyboard-and-mouse).

### Mac keyboard and mouse

When no controller is connected, the Mac defaults are:

| Input | Action |
|---|---|
| W / S | Move forward / backward |
| A / D | Strafe left / right |
| Mouse | Turn; look up/down while right click is held |
| Left click | Fire beam / drop bomb |
| Right click (hold) | Free-look / aim; Spider Ball where available |
| Shift (hold) | Lock on / target; scan and grapple context |
| F | Missile / Power Bomb |
| Space | Jump / Boost Ball |
| C | Morph Ball |
| Q / E | Combat Visor / Scan Visor |
| Z / X | Thermal Visor / X-Ray Visor |
| 1 / 2 / 3 / 4 | Power / Wave / Ice / Plasma Beam |
| Tab | Map |
| Arrow keys | Frontend, pause-menu, and map navigation |
| Enter | Start / pause / confirm frontend |
| Escape | Release mouse capture; press again for pause/back |

Right click retains Prime's distinct free-look/aim state: moving vertically
while it is held raises Samus's arm and keeps the selected pitch steady.
Releasing it exits aim and restores Prime's normal recenter behavior. Shift
retains lock-on/targeting, and right click also keeps the contextual Spider
Ball action. The four visor keys
mirror the visor selector shown in the HUD, while the number row handles the
four beam types. Connecting a controller gives the SDL gamepad path player-one
input instead of mixing two active devices together; disconnecting it restores
mouse and keyboard input.
