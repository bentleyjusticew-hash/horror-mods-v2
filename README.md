# ABYSSAL HORROR

A Minecraft Java 26.3 horror-survival modpack project for CurseForge.

**Target:** Minecraft 26.3  
**Planned loader:** Fabric  
**Java:** 25  
**Focus:** atmospheric horror, stalking entities, strange world events, eerie exploration, and multiplayer compatibility where the individual mod supports it.

## Current status

This repository contains the curated mod list and build notes. It is **not yet a finished CurseForge import ZIP**: exact CurseForge file IDs and dependency versions must be pinned before producing a valid export manifest. I am deliberately not inventing file IDs or silently mixing loaders.

## Core horror lineup

See [MODLIST.md](MODLIST.md) for the currently checked 26.3 projects, their roles, and compatibility notes.

The core direction is:
- **From The Fog** for slow-burn Herobrine sightings.
- **Whisper Dwellers** for multiple creatures, whispers, a flashlight, and an abyss dimension.
- **Araz (The Anomaly)** for an adaptive creature.
- **A Breach Happened** for psychological events, entities, and story elements.
- Additional ambient and exploration horror, added only when the exact 26.3 Fabric file is confirmed.

## Performance approach

- No shader pack enabled by default.
- Keep texture packs at 16x unless testing shows headroom.
- Add performance mods only after confirming their exact 26.3 Fabric builds.
- Test one new horror system at a time and keep a clean backup of worlds.

## Install target (once the export is built)

CurseForge App → Minecraft → Create Custom Profile → Import from ZIP.

## Build checklist

- [ ] Pin every mod to a confirmed Minecraft 26.3 Fabric file.
- [ ] Include required libraries and dependencies.
- [ ] Check client/server requirements and config defaults.
- [ ] Test a fresh single-player world.
- [ ] Test multiplayer with a separate test world/server.
- [ ] Export and validate the CurseForge manifest ZIP.
