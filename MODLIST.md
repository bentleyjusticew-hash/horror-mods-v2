# ABYSSAL HORROR — Mod list

**Target:** Minecraft 26.3 · **Loader:** Fabric  
Only entries with a 26.3 release/build and Fabric support shown on their project page or current CurseForge listing are included below. Some are beta builds; back up worlds before testing.

## Core horror

| Mod | What it adds | 26.3 / Fabric status | Notes |
|---|---|---|---|
| [From The Fog](https://www.curseforge.com/minecraft/mc-mods/from-the-fog/files/9600519) | Herobrine-style sightings and haunting | Confirmed 26.3; Fabric/Forge/NeoForge file | Release v1.11.4; file ID 9600519 |
| [Whisper Dwellers](https://www.curseforge.com/minecraft/mc-mods/whisper-dwellers) | Three creatures, whispers, flashlight, VHS-style presentation, and an abyss dimension | Confirmed 26.3 Fabric | Requires Fabric API; project says Fabric Loader 0.19.5+ and Java 25 |
| [Araz (The Anomaly)](https://www.curseforge.com/minecraft/mc-mods/araz-the-anomaly/files/all) | An entity that learns from player behavior | Confirmed 26.3 Fabric build | Current listed Fabric build is beta; GeckoLib and Fabric API requirements must be pinned |
| [A Breach Happened](https://www.curseforge.com/minecraft/mc-mods/a-breach-happened/files/all?page=1&pageSize=20&showAlphaFiles=hide&version=26.3) | Psychological horror, entities, strange events, sounds, and story | Confirmed 26.3; Fabric is among listed loaders | Confirm exact Fabric artifact and dependencies before export |
| [The Deep Void (Unofficial Port)](https://www.curseforge.com/minecraft/mc-mods/the-deep-void-unofficial-port) | A horror dimension beneath bedrock | Listed for 26.3; Fabric + another loader | Unofficial port; optional and needs a separate stability test |
| [Server-Side Horror](https://www.curseforge.com/minecraft/mc-mods/server-side-horror) | Configurable ambient horror | Listed for 26.3; Fabric + another loader | Good candidate for server-driven atmosphere |
| [Face of Horror](https://www.curseforge.com/minecraft/mc-mods/face-of-horror) | A watcher/stalker-style horror element | Listed for 26.3; Fabric + another loader | Add after checking its current file and dependencies |

## Atmosphere / utility candidates

| Mod | Purpose | Status |
|---|---|---|
| [Presence Footsteps](https://www.curseforge.com/minecraft/mc-mods/presence-footsteps) | More detailed block-dependent footsteps | Candidate; verify exact 26.3 Fabric file before adding |
| [The Graveyard](https://www.curseforge.com/minecraft/mc-mods/the-graveyard) | Graveyards, crypts, undead, and haunted structures | 26.3 is reported on the main project for Fabric/NeoForge; verify exact Fabric file and dependencies |

## Deliberately excluded for now

- **The Man From The Fog** and the original **Cave Dweller Reimagined**: their well-known releases are for older Minecraft versions, not a verified 26.3 Fabric build.
- **Shaders:** not enabled by default; performance comes first.
- **Create:** not part of the horror core. It can be considered as an optional add-on after confirming the exact 26.3 Fabric file and testing performance.

## Important

Do not put Forge or NeoForge JARs into this Fabric profile. A mod being listed for Minecraft 26.3 does not automatically mean its Fabric file is available. The CurseForge export should only be generated after each selected artifact and required library has been pinned.
