# ABYSSAL HORROR — pinned 26.3 Fabric roster

**Minecraft:** Java 26.3  
**Loader:** Fabric Loader 0.19.5  
**Java:** 25  
**CurseForge manifest:** [manifest.json](manifest.json)

The manifest now pins exact CurseForge project/file IDs. All entries below are the Fabric 26.3 files, not similarly named Forge or NeoForge files.

## Horror mods

| Mod | CurseForge file | Role |
|---|---|---|
| [From The Fog](https://www.curseforge.com/minecraft/mc-mods/from-the-fog/files/9600519) | 9600519 | Herobrine-style sightings and haunting |
| [Whisper Dwellers](https://www.curseforge.com/minecraft/mc-mods/whisper-dwellers/files/9084371) | 9084371 | Three creatures, whispers, and an abyss dimension |
| [Araz (The Anomaly)](https://www.curseforge.com/minecraft/mc-mods/araz-the-anomaly/files/9816603) | 9816603 | Adaptive stalker; beta build |
| [The Deep Void (Unofficial Port)](https://www.curseforge.com/minecraft/mc-mods/the-deep-void-unofficial-port/files/9932310) | 9932310 | Additional horror dimension |
| [Server-Side Horror](https://www.curseforge.com/minecraft/mc-mods/server-side-horror/files/9756442) | 9756442 | Configurable ambient events; server-side |
| [Face of Horror](https://www.curseforge.com/minecraft/mc-mods/face-of-horror/files/9329948) | 9329948 | Stalker encounters and eerie appearances |
| [The Inverted](https://www.curseforge.com/minecraft/mc-mods/the-inverted-horror-npc/files/9462252) | 9462252 | A mysterious watching entity |
| [Glimero Horror](https://www.curseforge.com/minecraft/mc-mods/glimero-horror/files/9734620) | 9734620 | Night-spawning horror creature |
| [The Reliquary](https://www.curseforge.com/minecraft/mc-mods/the-reliquary-horror-npc/files/9534917) | 9534917 | Flying horror encounter |
| [Nights of Sorrow](https://www.curseforge.com/minecraft/mc-mods/nights-of-sorrow/files/9289717) | 9289717 | Additional spooky content |

## Required libraries pinned in the manifest

| Library | CurseForge file | Used by |
|---|---:|---|
| [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api/files/9947836) | 9947836 | Required by several selected mods |
| [GeckoLib Fabric](https://www.curseforge.com/minecraft/mc-mods/geckolib/files/8945630) | 8945630 | Required by The Inverted, The Reliquary, and The Deep Void |
| [Deimos Lib Fabric](https://www.curseforge.com/minecraft/mc-mods/deimos-fabric-forge-neoforge/files/9377177) | 9377177 | Required by Server-Side Horror |

## Excluded / not pinned

- **Bloodbathen / Bloodbath Godzilla:** no confirmed 26.3 Fabric build was found. The older Forge build is not compatible with this Fabric profile. A genuine port would be separate development work and should not reuse another creator's assets without permission.
- **A Breach Happened:** the current 26.3 page lists multiple loaders, but its exact Fabric artifact was not pinned in this manifest. Keep it out until the actual file is confirmed.
- **Spooky Doors:** the currently surfaced CurseForge file was for 1.21.1, not 26.3.
- **Hollow Steve, Lucas, Shadeweaver, HIKI, Giant Alex Reimagined:** 26.3 pages exist, but their current main files are not all Fabric. Do not install a similarly named NeoForge file into this profile.
- **Shaders:** off by default for performance.

## First-launch settings

- Back up any existing world; test this pack in a fresh world first.
- Start with view distance around 6–8 chunks and simulation distance around 4–5.
- Keep shaders disabled and use 16x textures.
- If entity density or frame rate is rough, reduce the number of creature mods before increasing graphics settings.
- Install the same required mod set on both sides for multiplayer, except mods explicitly marked server-side or client-only.

## Testing still required

- [ ] Import the manifest as a CurseForge pack.
- [ ] Confirm CurseForge resolves every pinned file and dependency.
- [ ] Launch a fresh single-player world.
- [ ] Check logs for missing libraries or duplicate registrations.
- [ ] Test multiplayer only after single-player is stable.
- [ ] Export a final ZIP with the manifest and any overrides.
