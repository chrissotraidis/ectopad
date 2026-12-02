# EctoPad

<p align="center">
  <img src="assets/app-icon/EctoPad-AppIcon-1024.png" width="128" height="128" alt="EctoPad app icon">
</p>

<p align="center">
  <img alt="iOS and iPadOS 14+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-14%2B-0A84FF?logo=apple">
  <img alt="Apple Silicon macOS" src="https://img.shields.io/badge/macOS-Apple%20Silicon-0A84FF?logo=apple">
  <img alt="Metal through Dawn" src="https://img.shields.io/badge/renderer-Metal%20via%20Dawn-5E5CE6">
  <img alt="Native engine reimplementation" src="https://img.shields.io/badge/game%20code-native%20engine%20(Metaforce)-FF9F0A">
  <img alt="Paused until further notice" src="https://img.shields.io/badge/status-paused-D1242F">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the EctoPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Metroid Prime on iPhone, iPad and Apple Silicon Mac through Metaforce, with a complete Apple mobile layer.**
EctoPad added touch controls, on-device setup, native settings, diagnostics,
save-safe updates and targeted device fixes to the Metaforce engine.

> [!CAUTION]
> **EctoPad is paused until further notice.** There are no builds, downloads or
> support, and PadMint no longer offers it. Metaforce's developers have made
> its source private, and EctoPad will not redistribute it. You can still build
> from source if you have your own copies of the pinned sources (see
> [Building from source](#building-from-source)). Please don't ask the
> Metaforce developers for help with EctoPad.
>
> The rest of this page describes EctoPad as it was when it was last built
> (0.1.4, November 2026).

EctoPad is a downstream Apple integration of
[Metaforce](https://github.com/AxioDL/metaforce), the native Metroid Prime engine
originally authored by Jack Andersen and Phillip "Antidote" Stephens and developed
by its contributors. Metaforce and [Aurora](https://github.com/encounter/aurora)
provide the engine, game systems, Metal rendering path, controller foundation and
original iOS/tvOS platform support. EctoPad's touch overlay and `•••` menu come
from [SunPad](https://github.com/chrissotraidis/sunpad). See
[what EctoPad adds](docs/PLAYER_GUIDE.md#what-ectopad-adds) and [credits](CREDITS.md).

> [!NOTE]
> **AI disclosure:** EctoPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns EctoPad's workflow, not the authorship of its upstream projects.

<a id="getting-started"></a>
## Get EctoPad

There are no EctoPad builds right now. No IPA or Mac app is published, and PadMint
has nothing to build. The only way to run EctoPad is to build it yourself from your
own copies of the pinned sources, without support (see
[Building from source](#building-from-source)). It needs your own **Metroid Prime
(USA, Rev 2, `GM8E01`)** disc image ([game data](docs/GAME_DATA.md)).

If EctoPad is already on your device, never delete it to update, because that
removes the imported game data and saves. The [player guide](docs/PLAYER_GUIDE.md)
covers first launch, game data and controls.

## Current status

| Option | Status |
|---|---|
| Public IPA | **Not available** |
| PadMint | **Paused**, no build offered |
| Physical iPhone/iPad, own build | 0.1.4 reaches gameplay and installs in place with saves kept, with known visual defects |
| Apple Silicon macOS, own build | Playable development build |
| TestFlight / App Store | **Not available** |

The newest published release is
[0.1.3 (paused)](https://github.com/chrissotraidis/ectopad/releases/tag/v0.1.3),
which no longer carries a recipe or app. The last tested build, 0.1.4, plays the
opening Frigate sections. Two defects are confirmed on iPhone and iPad: some world
geometry renders black, and the first tutorial door stays visibly closed after it
opens. See the [full status and known limitations](docs/PLAYER_GUIDE.md#project-status),
[known issues](docs/KNOWN_ISSUES.md) and [technical debt](docs/TECH-DEBT.md).

## Frequently asked questions

<details>
<summary><strong>Where can I download the IPA?</strong></summary>

There is no public IPA right now, and none is planned while EctoPad is paused.
(The unlicensed zeus math and kabufuda memory-card libraries have been replaced
by EctoPad's own, in `components/`.) Please do not contact or pressure upstream
maintainers on EctoPad's behalf.

</details>

<details>
<summary><strong>What is EctoPad, and what is Metaforce?</strong></summary>

[Metaforce](https://github.com/AxioDL/metaforce) is the upstream native Metroid
Prime engine. It provides the game systems and, through Aurora, the underlying
rendering and platform foundation. EctoPad is a downstream Apple integration that
applies a documented patch set and adds the iPhone/iPad interface, touch controls,
on-device setup, settings, diagnostics and Apple-specific fixes. EctoPad does not
claim authorship of Metaforce, Aurora or their original iOS support.

</details>

<details>
<summary><strong>Is this emulation? Does this repository contain Metroid Prime?</strong></summary>

EctoPad runs Metaforce, a native reimplementation of the Metroid Prime engine.
Aurora translates the game-facing GX API through WebGPU/Dawn to Metal. EctoPad does
not emulate a GameCube or run other GameCube software. The repository contains no
game, disc image, extracted asset, save, key or signing material.

</details>

<details>
<summary><strong>Does it support controllers?</strong></summary>

Yes. SDL3 gamepad input feeds the original GameCube input model on macOS and
iOS/iPadOS, and a physical controller has been used for mobile gameplay. Physical
Mac controller models, rumble and broader reconnect testing remain open.

</details>

## Report a problem

EctoPad is paused, so bug reports are not being worked on. Please don't report
EctoPad problems to the Metaforce or Aurora projects either, because they don't
support EctoPad. The in-app **••• → Report a Problem** still exports a redacted
diagnostic log ([how it was meant to be used](docs/PLAYER_GUIDE.md#reporting-a-useful-visual-defect)).
Never upload the disc image, memory-card files, saves or signing material.

<a id="building-from-source"></a>
## Build and contribute

Building is unsupported while EctoPad is paused, and no help is offered. With your
own copies of the exact commits in [DEPENDENCIES.md](docs/DEPENDENCIES.md):

```sh
ECTOPAD_SOURCE_BASE=https://example.com/yours/ectopad bash scripts/bootstrap-workspace.sh
./scripts/build-macos.sh
```

Issues and pull requests are not being worked on.
[Build instructions](docs/BUILDING.md) · [Architecture and project map](docs/ARCHITECTURE.md) ·
[Testing](docs/TESTING.md) · [Release compliance](docs/RELEASE_COMPLIANCE.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for news. It is one community
for EctoPad and its sibling projects, such as KartPad, BlueWake and MeleePad.

## License

EctoPad's own code, patches, scripts, and documentation are licensed under the
GNU General Public License, version 3 or (at your option) any later version.
See [LICENSE](LICENSE). The app already combines GPL-3.0-or-later code from
SunPad, so the combined work is distributed under the same terms.

EctoPad builds on Metaforce, Aurora, Dawn, SDL3, nod, amuse, athena, logvisor,
soxr, SunPad's Apple application shell, and their contributors, and on the API of
AxioDL's zeus and kabufuda, which EctoPad reimplements. Each component retains its
own copyright and license. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
and [DEPENDENCIES.md](docs/DEPENDENCIES.md).

## Legal

EctoPad is an unofficial, fan-made project. It is not affiliated with, endorsed
by, or sponsored by Nintendo, Retro Studios, or Metroid Prime's rights holders.
Metroid Prime and related names and marks are trademarks of Nintendo (and their
respective owners). This repository contains no game data, disc images, or
extracted assets. To use it, you need your own legally obtained copy of the game,
and you build it yourself on your own machine. Please don't share game files or
builds made from them.
