# Burnout Revenge: Definitive Mod — Development Roadmap

Definitive Mod currently supports the North American PlayStation 2 release of Burnout Revenge (NTSC-U, SLUS-21242, CRC `D224D348`). The next development priorities are support for additional PS2 regions and a port of the mod to PC.

## Planned development

### Regional support for PlayStation 2

The PAL release is the first target for regional support. Each regional version requires a separate review of the game executable, adjustments to patch addresses and testing against the corresponding game CRC.

### PC port of Definitive Mod

The goal is to bring Definitive Mod to the [PC port of Burnout Revenge based on the original Xbox release](https://github.com/recomplicated/fourth-degree-burns) while preserving the option to enable gameplay changes individually. The PS2 patch file cannot run directly on PC, so each feature will require adaptation and testing.

Neither project has a scheduled release date.

## Features currently included in the PS2 patch

The current patch targets NTSC-U only. These options are already in `SLUS-21242_D224D348.pnach`; they are not planned work.

| Feature | Implementation |
| --- | --- |
| Progressive vehicle damage | Standard, Hardcore Limited Lives, Limited Lives and AI Only, each with Lite, Balanced and Extreme damage. |
| Rival AI and crashes | Harder AI (Lite, Medium, Hard, Insane), Fix Taken Out, AI Crashbreaker and its 75% option. |
| Player Crashbreaker limits | Two or three manual detonations per event, with an optional 20-second cooldown. |
| Traffic and wall impacts | Disable Traffic Check, Reduced Traffic (Light/Medium/Strong), No out of range removal, and Fragile Vehicles (Low/Medium/High). |
| World Tour rivals | **World Tour - Rivals by Rank** assigns ST to ranks 1–3, DX to 4–6, GT to 7–9 and Specials to rank 10. |
| Single Event | **Single Event Mod** replaces Multiplayer; optional **Rival Class Matching** uses the selected car's internal tier when **Select Rivals** is Off. |
| Medal goals | **Hell** and **Hell Plus** presets. Back up saves before using either; do not enable the standalone Hell Mod at the same time. |
| Camera, visuals and performance | Third-person rear view; Force LOD options; falling car parts; extra particles; race timer; 60 FPS menus and crashes/Crash Mode. There is no free-camera option in this patch. |
| Other gameplay and mode options | Boost Overheat, Crash mode vehicles always available, props options and Startup Movie Skip. |

[Project overview](README.md) · [User guide](docs/USER_GUIDE.md)
