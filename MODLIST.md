# ABYSSAL HORROR — 26.3 mod roster

**Target:** Minecraft Java 26.3  
**Loader:** Fabric  
**Profile:** Single-player first; multiplayer only where each mod supports it.  
**Rule:** Never mix Forge/NeoForge jars into this Fabric profile.

This is the expanded roster based on current CurseForge 26.3 search listings. The exact downloadable file for every project still needs to be pinned and checked before a final CurseForge export is made. A project appearing in a 26.3 search is not, by itself, proof that every file or dependency is compatible.

## Main horror roster

| Project | Role | Selection notes |
|---|---|---|
| [From The Fog](https://www.curseforge.com/minecraft/mc-mods/from-the-fog) | Slow-burn Herobrine-style haunting | Core pick; use its 26.3 Fabric file. |
| [Whisper Dwellers](https://www.curseforge.com/minecraft/mc-mods/whisper-dwellers) | Multiple stalking creatures, whispers, and an abyss dimension | Core pick; check Fabric API and loader requirements. |
| [Araz (The Anomaly)](https://www.curseforge.com/minecraft/mc-mods/araz-the-anomaly) | Adaptive stalker that learns player behavior | Beta-style build; check GeckoLib and Fabric API. |
| [A Breach Happened](https://www.curseforge.com/minecraft/mc-mods/a-breach-happened) | Psychological horror, events, entities, and story | Core pick; choose Fabric artifact only. |
| [The Deep Void (Unofficial Port)](https://www.curseforge.com/minecraft/mc-mods/the-deep-void-unofficial-port) | Horror dimension beneath bedrock | Optional; unofficial port, test separately. |
| [Face of Horror](https://www.curseforge.com/minecraft/mc-mods/face-of-horror) | Stalker-style encounters | Optional encounter mod. |
| [Hollow Steve [HORROR]](https://www.curseforge.com/minecraft/mc-mods/hollow-steve-horror) | Persistent horror boss/stalker | Optional; check spawn frequency and difficulty config. |
| [Glimero Horror](https://www.curseforge.com/minecraft/mc-mods/glimero-horror) | Night-spawning tentacled horror | Optional encounter mod. |
| [The Inverted [Horror NPC]](https://www.curseforge.com/minecraft/mc-mods/the-inverted-horror-npc) | Mysterious hostile NPC | Optional; test with other spawn systems. |
| [Shadeweaver — Horror Spider](https://www.curseforge.com/minecraft/mc-mods/shadeweaver-horror-spider) | Stalking spider encounter | Optional; can be disabled if too many hostile spawns. |
| [HIKI: The Unseen Horror](https://www.curseforge.com/minecraft/mc-mods/hiki-the-unseen-horror) | Additional horror mobs and events | Optional; verify exact Fabric file. |
| [The Reliquary [Horror NPC]](https://www.curseforge.com/minecraft/mc-mods/the-reliquary-horror-npc) | Flying horror encounter | Optional; verify exact Fabric file. |
| [Giant Alex Reimagined](https://www.curseforge.com/minecraft/mc-mods/giant-alex-reimagined) | Giant-creature creepypasta encounter | Optional; check config and spawn balance. |
| [Lucas (Horror)](https://www.curseforge.com/minecraft/mc-mods/lucas-horror) | Creepypasta-inspired creature | Optional. |
| [Elias Brine: A Herobrine Haunting](https://www.curseforge.com/minecraft/mc-mods/elias-brine-a-herobrine-haunting) | Herobrine-inspired strange encounters | Optional; may overlap with From The Fog. |
| [World 1.Old](https://www.curseforge.com/minecraft/mc-mods/world-1-old) | Alpha-era atmosphere, structures, and entities | Optional exploration layer. |
| [Watching Dark](https://www.curseforge.com/minecraft/mc-mods/watching-dark) | Unsettling presence watching the player | Optional atmosphere layer. |

## Atmosphere and quality

| Project | Role | Selection notes |
|---|---|---|
| [Spooky Doors](https://www.curseforge.com/minecraft/mc-mods/spooky-doors) | Doors behave in unsettling ways | 26.3 Fabric listing; strong atmosphere pick. |
| [Presence Footsteps](https://www.curseforge.com/minecraft/mc-mods/presence-footsteps) | More detailed surface-dependent footsteps | Use the 26.3 Fabric build; client-side audio. |
| [Sodium](https://modrinth.com/mod/sodium) | Rendering performance | Include only a matching 26.3 Fabric release. |
| Fabric API | Common Fabric dependency | Pin the exact build required by selected mods. |
| GeckoLib | Animated entity library | Include if the chosen Araz build requires it. |

## Special request: Bloodbath Godzilla

The Bloodbathen/Godzilla-style mod previously identified is for an older Forge version, not this 26.3 Fabric profile. It is **not included** because it would make the pack fail to load. A proper port would require the original author's permission where applicable, new 3D assets/animations, and a compatible Fabric implementation. Do not add its old jar to this profile.

## Pack tuning

- Start with the core horror mods, then add optional creature mods in small batches.
- Keep shaders off by default and use a 16x resource pack.
- Reduce or disable overlapping spawn systems if nights become unplayable.
- Back up worlds before adding/removing world-generation or dimension mods.
- Test a new world before using an existing survival save.
- Keep client-only mods off a dedicated server unless their project explicitly supports server use.

## Export gate

Before creating a CurseForge import ZIP, pin each selected project to its exact 26.3 Fabric file and verify:
1. Minecraft version and loader on the actual file page.
2. Required libraries and their exact versions.
3. Client/server environment.
4. Duplicate or conflicting entity/spawn systems.
5. A clean launch and new-world test.

A final export must not contain guessed file IDs or unverified jars.
