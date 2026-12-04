# ABYSSAL HORROR 0.1.0 — pinned 26.3 Fabric roster

**Minecraft:** Java 26.3  
**Loader:** Fabric Loader 0.19.5  
**Java:** 25  
**CurseForge manifest:** [manifest.json](manifest.json)

## Horror mods

| Mod | CurseForge file | Role |
|---|---:|---|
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

| Library | CurseForge file |
|---|---:|
| [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api/files/9947836) | 9947836 |
| [GeckoLib Fabric](https://www.curseforge.com/minecraft/mc-mods/geckolib/files/8945630) | 8945630 |
| [Deimos Lib Fabric](https://www.curseforge.com/minecraft/mc-mods/deimos-fabric-forge-neoforge/files/9377177) | 9377177 |

## Not included

- **Bloodbathen / Bloodbath Godzilla:** no confirmed 26.3 Fabric build; the older Forge build cannot be used in this Fabric profile.
- **A Breach Happened:** add only after its exact Fabric file and dependencies are pinned.
- **Spooky Doors:** the surfaced file was for 1.21.1, not 26.3.
- **Giant Alex Reimagined, World 1.Old, The Murk, Elias Brine:** removed from this version at the user's request.

## First-launch settings

- Back up existing worlds; test in a fresh world first.
- Start with view distance around 6–8 chunks and simulation distance around 4–5.
- Keep shaders disabled and use 16x textures.
- If entity density or frame rate is rough, disable optional creature mods in batches.
- World-generation mods should be tested in a new world.

## Testing still required

- [ ] Import the manifest through CurseForge.
- [ ] Confirm CurseForge resolves every pinned file and dependency.
- [ ] Launch a fresh single-player world.
- [ ] Check logs for missing libraries or duplicate registrations.
