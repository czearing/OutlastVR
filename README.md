# Outlast VR

[![Build](https://github.com/czearing/OutlastVR/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/czearing/OutlastVR/actions/workflows/build.yml) [![Downloads](https://img.shields.io/github/downloads/czearing/OutlastVR/total)](https://github.com/czearing/OutlastVR/releases)

**Outlast (2013) in VR, with single-pass stereo, tracked head and hands, and
OpenXR motion controls.** An unofficial community mod for the original game.

**[Download](https://github.com/czearing/OutlastVR/releases)** | [Installation](#installation) | [Controls](https://github.com/czearing/OutlastVR/blob/master/docs/controls.md) | [Troubleshooting](https://github.com/czearing/OutlastVR/blob/master/docs/troubleshooting.md) | [Report a bug](https://github.com/czearing/OutlastVR/issues/new/choose)

| Mount Massive Asylum | Tracked hands |
| :---: | :---: |
| <img src="https://github.com/czearing/OutlastVR/blob/master/docs/images/asylum-lobby.png?raw=true" alt="Mount Massive's main lobby, captured by the VR mod" width="384"> | <img src="https://github.com/czearing/OutlastVR/blob/master/docs/images/lobby-hands.png?raw=true" alt="Tracked hands in Outlast's asylum lobby" width="384"> |

*In-game captures from earlier development builds.
[Image details](https://github.com/czearing/OutlastVR/blob/master/docs/images/README.md).*

> **Pre-release software.** Full-campaign and headset/runtime coverage are still
> incomplete. Read your download's release notes for its changes and known issues.

## Features

- **Single-pass stereo:** instanced world rendering for both eyes, without
  rendering the world a second time.
- **Tracked head and hands:** positional headset tracking and motion-controller
  input, with left- and right-handed layouts.
- **Comfort options:** snap or smooth turning, seated play, physical or button
  crouching, and configurable movement direction.
- **Full-view night vision:** the game's night-vision effects without the
  camcorder HUD. The experimental physical camcorder is off by default.
- **Desktop mirror and recording:** a left-eye view for desktop viewing and
  OBS capture, without a second world render.

## Requirements

- **64-bit Outlast (2013).** Not Outlast 2 or The Outlast Trials.
- Windows 10/11 and a DirectX 12-capable GPU.
- A PC VR headset, motion controllers and an active OpenXR runtime.

See [compatibility](https://github.com/czearing/OutlastVR/blob/master/docs/compatibility.md)
for game-build detection and included controller bindings. Included bindings do
not mean every headset/controller combination has been played.

## Installation

1. Download the Windows ZIP from [Releases](https://github.com/czearing/OutlastVR/releases),
   not GitHub's source-code ZIP. Read that version's release notes.
2. With the game closed, extract **all** files beside
   `Outlast\Binaries\Win64\OLGame.exe`.
3. Start your headset runtime, then launch Outlast normally through Steam or
   `OLGame.exe`. The included `d3d9.dll` loads the mod automatically.

**Already using another mod's `d3d9.dll`?** Back it up before installing.
Do not overwrite another injector without keeping a rollback.

Use Outlast's default gamepad layout **A**. Press **F8** to recenter, or hold
both stick clicks for one second. Press **F10** for VR settings; changes apply
for the current session. See [controls](https://github.com/czearing/OutlastVR/blob/master/docs/controls.md)
for the settings-panel inputs available in your build.

For recording, use OBS Window Capture on **Outlast VR - Desktop**, or capture
the display. The mirror copies the existing left eye, not a second world render.

**Optional standalone launcher:** extract to a separate folder and set
`[game] executable` in `OutlastVR.ini` to your `OLGame.exe` path. Start with
`OutlastVRLauncher.exe`. Its `--verify` option checks compatibility without
launching the game.

## Updating and uninstalling

Close the game before updating. Back up `OutlastVR.ini`, extract the new release,
then restore your settings. Check the release notes for any new options.

The mod does not replace the game executable. To launch normally without VR,
rename the mod's `d3d9.dll` to `d3d9.dll.disabled` and do not use the VR launcher.
To uninstall, remove only the files supplied by the mod ZIP and restore any
previously backed-up injector.

## Help and support

| Guide | Contents |
| --- | --- |
| [Controls](https://github.com/czearing/OutlastVR/blob/master/docs/controls.md) | Bindings, handedness, interactions and recentering |
| [Settings](https://github.com/czearing/OutlastVR/blob/master/docs/settings.md) | Comfort options, defaults and experimental features |
| [Troubleshooting](https://github.com/czearing/OutlastVR/blob/master/docs/troubleshooting.md) | Startup, performance and display problems |

Check [existing issues](https://github.com/czearing/OutlastVR/issues) before
[opening a bug report](https://github.com/czearing/OutlastVR/issues/new/choose).
Include your mod version, headset/controllers, OpenXR runtime, GPU and steps
to reproduce. See [reporting instructions](https://github.com/czearing/OutlastVR/blob/master/docs/troubleshooting.md#report-a-problem)
for logs and privacy guidance.

## Development

[Build from source](https://github.com/czearing/OutlastVR/blob/master/docs/building.md) ·
[Testing](https://github.com/czearing/OutlastVR/blob/master/docs/testing.md) ·
[Contributing](https://github.com/czearing/OutlastVR/blob/master/CONTRIBUTING.md)

MIT-licensed original code. See [third-party notices](THIRD_PARTY_NOTICES.md).
Outlast and its game imagery belong to Red Barrels. This mod is not affiliated
with or endorsed by Red Barrels.
