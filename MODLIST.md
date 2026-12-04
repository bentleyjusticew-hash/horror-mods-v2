# ABYSSAL HORROR 0.2.0 — expanded 26.3 Fabric roster

**Minecraft:** Java 26.3  
**Loader:** Fabric Loader 0.19.5  
**Java:** 25  
**CurseForge manifest:** [manifest.json](manifest.json)

This roster is manifest-driven. Each newly added mod below has a specific CurseForge file listed for Minecraft 26.3 + Fabric. This is a curated profile, not yet a game-launch-tested release.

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
| [Giant Alex Reimagined](https://www.curseforge.com/minecraft/mc-mods/giant-alex-reimagined/files/9663486) | 9663486 | Giant figure that appears at a distance |
| [World 1.Old](https://www.curseforge.com/minecraft/mc-mods/world-1-old/files/9810139) | 9810139 | Alpha-inspired world atmosphere, entities, and strange structures |
| [The Murk — Darkness Consumes](https://www.curseforge.com/minecraft/mc-mods/the-murk-darkness-consumes/files/8931202) | 8931202 | Darkness becomes a gameplay threat |
| [Elias Brine: A Herobrine Haunting](https://www.curseforge.com/minecraft/mc-mods/elias-brine-a-herobrine-haunting/files/8970297) | 8970297 | Rare sightings, eerie events, and old-Minecraft atmosphere |

## Required libraries pinned in the manifest

| Library | CurseForge file | Used by |
|---|---:|---|
| [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api/files/9947836) | 9947836 | Required by several selected mods |
| [GeckoLib Fabric](https://www.curseforge.com/minecraft/mc-mods/geckolib/files/8945630) | 8945630 | Animated entity library |
| [Deimos Lib Fabric](https://www.curseforge.com/minecraft/mc-mods/deimos-fabric-forge-neoforge/files/9377177) | 9377177 | Required by Server-Side Horror |

## Not included yet

- **Bloodbathen / Bloodbath Godzilla:** no confirmed 26.3 Fabric build. Its older Forge build cannot be dropped into this Fabric profile.
- **Hollow Contract:** promising 26.3 co-op horror, but it needs a matching mod, datapack, and resource pack plus Fabric Loader 0.20.1 / Fabric API 0.161.0 or newer. It should be integrated as a complete set, not as a lone jar.
- **A Breach Happened:** 26.3 support is listed; add only after pinning its exact Fabric file and checking its dependencies.
- **Spooky Doors:** the surfaced file was for 1.21.1, not 26.3.

## First-launch settings

- Back up existing worlds; test in a fresh world first.
- Start with view distance around 6–8 chunks and simulation distance around 4–5.
- Keep shaders disabled and use 16x textures.
- If entity density or frame rate is rough, disable optional creature mods in batches.
- World-generation mods should be tested in a new world.
- For multiplayer, install the same required mod set on both sides except mods explicitly marked server-side or client-only.

## Testing still required

- [ ] Import the manifest through CurseForge.
- [ ] Confirm CurseForge resolves every pinned file and dependency.
- [ ] Launch a fresh single-player world.
- [ ] Check logs for missing libraries or duplicate registrations.
- [ ] Test multiplayer only after single-player is stable.
- [ ] Export a final ZIP with the manifest and any overrides.
