# Nuclear Option mod playtests

Public playtest builds for four unofficial Nuclear Option mods.

This project is an unofficial community modification and is not affiliated with, sponsored by, or endorsed by Shockfront Studios Pty Ltd. Original Nuclear Option assets, vehicle designs, audio, and code are Copyright Shockfront Studios Pty Ltd 2026. All rights reserved.

Nuclear Option, the Nuclear Option logo, Shockfront Studios, the Shockfront Studios logo, and all associated logos, illustrations, images, names, vehicles, aircraft, locations, weapons, characters, and the distinctive likeness thereof, are either ® or ™, and/or © Shockfront Studios Pty Ltd, variably registered around the world. Developed and published by Shockfront Studios Pty Ltd. All other trademarks, logos, and copyrights are property of their respective owners.

## Current downloads

| Mod | Build | What it adds |
| --- | --- | --- |
| NO Infantry (Nuclear Option 0.35 / Cold Front) | [0.8.35 playtest](https://github.com/Leopodeo/NOInfantry-playtest/releases/download/noinfantry-v0.8.35/NOInfantry-0.8.35-Playtest.zip) · [notes](https://github.com/Leopodeo/NOInfantry-playtest/releases/tag/noinfantry-v0.8.35) | Cabin display fix for both aircraft cargo paths; corrected visual-pack game version. Requires Blueprinter 2.2.0. |
| NO Infantry (previous controls & passenger visuals playtest) | [0.8.34 playtest](https://github.com/Leopodeo/NOInfantry-playtest/releases/download/noinfantry-v0.8.34/NOInfantry-0.8.34-Playtest.zip) · [notes](https://github.com/Leopodeo/NOInfantry-playtest/releases/tag/noinfantry-v0.8.34) | Native INF map panel, redesigned cargo and transport controls, passenger visual hotfix for Tarantula and Mercator. Requires Blueprinter 2.2.0. |
| NO Infantry (previous streets & buildings playtest) | [0.8.32 playtest](https://github.com/Leopodeo/NOInfantry-playtest/releases/download/noinfantry-v0.8.32/NOInfantry-0.8.32-Playtest.zip) · [notes](https://github.com/Leopodeo/NOInfantry-playtest/releases/tag/noinfantry-v0.8.32) | Improved character navigation, building transitions, F7 occupancy status and idle animations. Requires Blueprinter 2.2.0. |
| NO Infantry (previous visuals & sound playtest) | [0.8.31 playtest](https://github.com/Leopodeo/NOInfantry-playtest/releases/download/noinfantry-v0.8.31/NOInfantry-0.8.31-Playtest.zip) · [notes](https://github.com/Leopodeo/NOInfantry-playtest/releases/tag/noinfantry-v0.8.31) | New soldier models, movement and transport animations, and 82 sound clips. Requires Blueprinter 2.2.0. |
| NO Infantry (previous 0.35 playtest) | [0.8.18 prerelease](https://github.com/Leopodeo/NOInfantry-playtest/releases/download/noinfantry-v0.8.18/NOInfantry-0.8.18.zip) · [notes](https://github.com/Leopodeo/NOInfantry-playtest/releases/tag/noinfantry-v0.8.18) | C-75 Mercator infantry transport, F6/F7 transition fixes, and built-in visual loading compatible with Blueprinter 2.2.0. |
| NO Infantry (older game builds) | [0.7.49.5](https://github.com/Leopodeo/NOInfantry-playtest/releases/download/playtest-2026-12-09/NOInfantry-v0.7.49.5.zip) · [notes](https://github.com/Leopodeo/NOInfantry-playtest/releases/tag/playtest-2026-12-09) | Infantry squads, transport and deployment, integrated map crew orders, and separate Grasshopper pylon loadouts on supported aircraft. |
| NO Editor Tools | [0.8.6](https://github.com/Leopodeo/NOInfantry-playtest/releases/download/noeditortools-v0.8.6/NOEditorTools-v0.8.6.zip) · [notes](https://github.com/Leopodeo/NOInfantry-playtest/releases/tag/noeditortools-v0.8.6) | Custom mission objectives and outcomes. Play Audio follows Master Volume and allows per-clip gain from 0 to 2. |
| AMMDD (Automatic Modded Mission Dependency Downloader) | [0.6.9](https://github.com/Leopodeo/NOInfantry-playtest/releases/download/ammdd-0.6.9/AMMDD-0.6.9.zip) · [notes](https://github.com/Leopodeo/NOInfantry-playtest/releases/tag/ammdd-0.6.9) | Installs mission dependencies and separate audio packs. Includes audio receipt repair and supported in-place upgrades for pinned packages. |
| NuclearScript | [0.5.0](https://github.com/Leopodeo/NOInfantry-playtest/releases/tag/playtest-2026-12-09) | Optional mission scripting framework. Download the NuclearScript ZIP from the bundle; runtime-generated objectives are offline-only in this build. |

## Install

1. Close Nuclear Option and install BepInEx 5 if needed.
2. Download the named mod ZIP from **Assets**, not GitHub’s automatically generated **Source code** ZIP. For NO Infantry 0.8.35, 0.8.34, 0.8.32, 0.8.31 or 0.8.18, replace the entire `BepInEx/plugins/NOInfantry` folder with the `NOInfantry` folder from the ZIP. Keep your configuration. For older packages that include a `BepInEx` folder, merge that folder into the game directory.
3. NO Infantry 0.8.35, 0.8.34, 0.8.32 and 0.8.31 require [Blueprinter 2.2.0](https://github.com/nikkorap/NOBlueprinter-Releases/releases/tag/2.2.0). Keep the matching visual pack and `Audio` folder alongside the DLL. For 0.8.35, replace the entire folder rather than merging; remove any leftover 0.8.31 visual pack and keep only `NOInfantryVisuals_0.8.35.nobp`. For older NO Infantry builds, use [Blueprinter 2.1.2](https://github.com/nikkorap/NOBlueprinter-Releases/releases/tag/2.1.2) for the included visuals and remove the old standalone Map Crew Orders add-on if installed. NO Infantry 0.8.18 loads its own visuals and does not require Blueprinter for them. When updating NO Editor Tools, keep your existing `Packs` folder.
4. For missions with an AMMDD manifest, select the mission in **Single Player** and choose **Install & Play** if dependencies are missing.

The [Five Minutes to Midnight audio pack](https://github.com/Leopodeo/NOInfantry-playtest/releases/tag/midnight-audio-v2) is distributed separately. The Workshop mission now points to v2. Use AMMDD 0.6.9 if updating an existing audio install. It is not bundled with AMMDD or NO Editor Tools. NuclearScript is not required for Five Minutes to Midnight.

## Playtest notes

- NO Infantry 0.8.35 suppressed duplicate ground meshes across all three tested aircraft and both cargo paths. All 30 fresh and recovered jumpers regained their distant models after release; Blueprinter 2.2.0 loaded the updated pack without the stale-version warning. These are isolated offline tests; multiplayer and third-party aircraft remain unverified. Existing mission dependency links are unchanged.
- NO Infantry 0.8.34 incorporates the six focused offline controls checks from 0.8.33 and a passenger visual hotfix independently checked on the Ibis, Tarantula and Mercator. All 30 passenger rigs remained visible and extra display meshes were suppressed. Multiplayer, third-party aircraft and other screen sizes are unverified. Existing mission dependency links are unchanged.
- NO Infantry 0.8.32 passed ten targeted offline game runs, including individual and paired navigation, building transitions, ground-vehicle reboarding and aircraft transfers. Multiplayer and unscripted missions remain unverified. Buildings use simulated indoor positions rather than room-by-room navigation. Existing mission dependency links are unchanged.
- NO Infantry 0.8.31 passed ten targeted offline checks, including Ibis and Tarantula transfers and ground-vehicle reboarding. Multiplayer and large battles remain unverified. The urban gameplay overhaul is not in this build. Existing mission dependency links are unchanged.
- NO Infantry 0.8.18 targets Nuclear Option 0.35 only. Offline Mercator unloading and reboarding were verified with Blueprinter 2.2.0; multiplayer and full-cabin visuals remain unverified. Existing mission dependency links were not raised to this prerelease.
- AMMDD 0.6.9 passed 115 automated checks. The full clean-profile install, restart, and mission playback still need a live playtest.
- NO Editor Tools 0.8.6 passed 144 automated checks. The boosted audio has not been verified in-game.
- To report a bug, include the mod and game versions, mission name, solo or multiplayer, steps to reproduce it, and the relevant part of `BepInEx/LogOutput.log`.

[Older builds and release notes](https://github.com/Leopodeo/NOInfantry-playtest/releases) remain available.
