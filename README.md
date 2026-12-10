# Nuclear Option mod playtests

Public playtest builds for four unofficial Nuclear Option mods.

## Current downloads

| Mod | Build | What it adds |
| --- | --- | --- |
| NO Infantry | [0.7.49.5](https://github.com/Leopodeo/NOInfantry-playtest/releases/download/playtest-2026-12-09/NOInfantry-v0.7.49.5.zip) · [notes](https://github.com/Leopodeo/NOInfantry-playtest/releases/tag/playtest-2026-12-09) | Infantry squads, transport and deployment, integrated map crew orders, and separate Grasshopper pylon loadouts on supported aircraft. |
| NO Editor Tools | [0.8.6](https://github.com/Leopodeo/NOInfantry-playtest/releases/download/noeditortools-v0.8.6/NOEditorTools-v0.8.6.zip) · [notes](https://github.com/Leopodeo/NOInfantry-playtest/releases/tag/noeditortools-v0.8.6) | Custom mission objectives and outcomes. Play Audio follows Master Volume and allows per-clip gain from 0 to 2. |
| AMMDD (Automatic Modded Mission Dependency Downloader) | [0.6.9](https://github.com/Leopodeo/NOInfantry-playtest/releases/download/ammdd-0.6.9/AMMDD-0.6.9.zip) · [notes](https://github.com/Leopodeo/NOInfantry-playtest/releases/tag/ammdd-0.6.9) | Installs mission dependencies and separate audio packs. Includes audio receipt repair and supported in-place upgrades for pinned packages. |
| NuclearScript | [0.5.0](https://github.com/Leopodeo/NOInfantry-playtest/releases/tag/playtest-2026-12-09) | Optional mission scripting framework. Download the NuclearScript ZIP from the bundle; runtime-generated objectives are offline-only in this build. |

## Install

1. Close Nuclear Option and install BepInEx 5 if needed.
2. Download the named mod ZIP from **Assets**, not GitHub’s automatically generated **Source code** ZIP. Merge its `BepInEx` folder into your game directory.
3. For NO Infantry, use [Blueprinter 2.1.2](https://github.com/nikkorap/NOBlueprinter-Releases/releases/tag/2.1.2) for the included visuals and remove the old standalone Map Crew Orders add-on if installed. When updating NO Editor Tools, keep your existing `Packs` folder.
4. For missions with an AMMDD manifest, select the mission in **Single Player** and choose **Install & Play** if dependencies are missing.

The [Five Minutes to Midnight audio pack](https://github.com/Leopodeo/NOInfantry-playtest/releases/tag/midnight-audio-v2) is distributed separately. The Workshop mission now points to v2. Use AMMDD 0.6.9 if updating an existing audio install. It is not bundled with AMMDD or NO Editor Tools. NuclearScript is not required for Five Minutes to Midnight.

## Playtest notes

- AMMDD 0.6.9 passed 115 automated checks. The full clean-profile install, restart, and mission playback still need a live playtest.
- NO Editor Tools 0.8.6 passed 144 automated checks. The boosted audio has not been verified in-game.
- To report a bug, include the mod and game versions, mission name, solo or multiplayer, steps to reproduce it, and the relevant part of `BepInEx/LogOutput.log`.

[Older builds and release notes](https://github.com/Leopodeo/NOInfantry-playtest/releases) remain available.
