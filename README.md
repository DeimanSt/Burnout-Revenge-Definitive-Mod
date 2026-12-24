<p align="center">
  <img src="assets/logo.webp" alt="Burnout Revenge: Definitive Mod" width="960">
</p>

# Burnout Revenge: Definitive Mod

**An unofficial mod, with optional gameplay overhaul for Burnout Revenge on PS2, built for PCSX2.**  
NTSC-U · SLUS-21242 · CRC `D224D348` · Formerly *Re:Balanced*

[Watch the gameplay showcase on Reddit](https://www.reddit.com/r/Burnout/comments/1yrbkgi/burnout_revenge_definitive_mod_gameplay_showcase/) · [User manual](docs/USER_GUIDE.md) · [Future mods](ROADMAP.md) · [Installation](#installation) · [Damage options](#progressive-vehicle-damage) · [Credits](#credits)

Definitive Mod is a configurable gameplay overhaul for the PS2 version of Burnout Revenge. It combines original patches with contributions from the Burnout modding community. Options can be enabled individually, including progressive vehicle damage for players who want to retain crash damage without using the other gameplay changes.

## Installation

1. Check your copy of Burnout Revenge in PCSX2. This patch targets the US release, **SLUS-21242**, with game CRC **D224D348**. Other regions need separate ports.
2. Back up your memory card, especially if you plan to change medal goals.
3. Download the complete `SLUS-21242_D224D348.pnach` file. If you're viewing it on GitHub, use **Download raw file**.
4. Place it in PCSX2’s configured `patches` or `cheats` folder. Move older copies and standalone versions of the same mods out of the active folders.
5. Open the game's **Properties** in PCSX2, open **Patches** or **Cheats** , and enable the options you want. Most gameplay changes are under **Re-Balanced**.
6. Start the game from a full shutdown. Restart it after changing presets. Loading an old save state can bring back code from a previous setup.

## Where to start

| If you want… | Try these options |
| --- | --- |
| Visible damage without a crash limit | Standard → Balanced |
| A tougher World Tour | World Tour - Rivals by Rank + Harder AI → Hard |
| A survival race without speed penalties | Limited Lives → Balanced |
| A taste of Burnout 3 | Disable Traffic Check + Reduced Traffic → Medium |
| A little chaos | AI Crashbreaker in a Crashbreaker-enabled event |

Start with one setup and add more once you know how it feels.

## Progressive Vehicle Damage

Your car can come back from a wreck with loose doors, missing panels and wheels that wobble as you drive. The next crash adds to the damage.

**Pick one combination** of a ruleset and a damage level. For example, choose **Limited Lives → Balanced** on its own.

| Ruleset | What happens after a crash |
| --- | --- |
| **Standard** | You and your rivals keep the damage. There's no extra crash limit. |
| **Hardcore Limited Lives** | Each crash costs you speed. Seven crashes can end your event. |
| **Limited Lives** | Same crash limit, with full speed after respawning. |
| **AI Only** | Rivals keep their damage. Your car repairs as usual. |

**Lite** keeps dents small while parts come loose. **Balanced** adds moderate deformation. **Extreme** lets the bodywork take the full hit.

In both Limited Lives variants, watch for smoke and sparks. Where the Race elimination logic is available, crash six brings up **DAMAGE CRITICAL**. Crash seven means **TOTALED!** You're out, and your event rating drops to **OK**, even if you were leading with **Awesome**. Your World Tour rank stays intact.

> [!IMPORTANT]
> Progressive damage is intended for single player and excludes Road Rage and Crash.

## World Tour and Single Event

I used to go back to the early World Tour events in an ST and find myself racing GTs and Specials. **World Tour - Rivals by Rank** gives each stage its own field of opponents.

| World Tour rank | Rival cars |
| --- | --- |
| 1–3 | ST |
| 4–6 | DX |
| 7–9 | GT |
| 10 | Specials |

This experimental option covers Race, Road Rage, Eliminator and Grand Prix. It leaves your own car selection alone.

For **Single Event**, enable **Single Event Mod** and **Rival Class Matching**, then set **Select Rivals** to **Off**. This experimental option uses the internal tier of your chosen car. It can repeat models or fall back to the game's usual selection if it finds no match.

## Rival AI

Choose **one** Harder AI level — **Lite**, **Medium**, **Hard** or **Insane**. Higher difficulties put more pressure on you through faster cornering, longer blocks and more frequent takedown attempts.

**Insane** includes No Let-Up. In Race, it also adjusts how rivals react to traffic, look for gaps, brake and lift off the boost. Road Rage, Eliminator and Grand Prix use the Smarter AI adjustments. Traffic avoidance is still experimental. Rivals can hesitate, pick a bad lane or run straight into a truck.

**Fix Taken Out** aims to keep rival wrecks dangerous, even in midair, while reducing instant crashes when you're still pushing a rival into a wall.

## Crashbreakers

In single-player Race, Road Rage, Eliminator and Grand Prix events with Crashbreakers enabled, **AI Crashbreaker** gives rivals a chance to detonate after hitting traffic or a wall. Recent contact with the player is filtered out to reduce instant retaliation after a takedown.

- The default chance is **3 in 8** per eligible wreck, with a target strength around **×3**.
- **AI Crashbreaker - 75 percent** raises that to **6 in 8**. Enable it alongside the base AI Crashbreaker option.
- For your own car, choose a limit of **2 or 3** manual detonations per event. You can add a **20-second cooldown** to either limit or use the cooldown alone.

## Other options in the patch

The `.pnach` also includes these optional features:

- **Single Event Mod** replaces Multiplayer with a Single Event mode. For class-matched rivals, enable **Rival Class Matching** too and set **Select Rivals** to **Off**.
- **Crash mode vehicles always available** makes Crash vehicles selectable in other modes.
- **Props** can be enabled in World Tour Road Rage, Multiplayer/Single Event Road Rage, or Traffic Attack. **Props Air Fix** prevents props from launching your car.
- **Third person rear view** keeps the third-person camera while looking behind. This is the camera option included in this patch; it does not include a free camera.
- **Force LOD** can keep race-car reflections or force race cars to LOD 5. Other visual options enable falling car parts during takedowns and traffic checks or render extra driving particles.
- **Race mode timer → Total time** displays a timer that does not reset between laps.
- **60 FPS Menus** and **60 FPS Crashes & Crash Mode** apply to those named parts of the game; they are not a general 60 FPS gameplay patch.
- **No out of range removal** prevents the game from removing crashing traffic when it gets out of range.
- **Startup Movie Skip** skips the EA, Criterion or ATTR intro clips when you briefly hold **START** by itself.
- **Boost Overheat mechanic** is included as a separate gameplay option. Leave it off when using either Limited Lives damage variant.

## Traffic and wall impacts

**Disable Traffic Check** makes same-direction traffic a hazard again. **Reduced Traffic** lets you thin out the roads independently. Both preserve normal behavior in Traffic Attack and Crash.

Choose one traffic preset — **Light (60)**, **Medium (36)** or **Strong (16)**. The numbers are internal group limits, not percentages or exact counts of cars on screen. Lower values mean less traffic. Reduced Traffic expects the original traffic pool.

**Fragile Vehicles** adds extra crash checks for wall impacts. Pick one threshold. Normal crashes can still happen below it.

| Fragility | Threshold |
| --- | --- |
| Low | 209 mph / 336 km/h |
| Medium | 170 mph / 274 km/h |
| High | 140 mph / 225 km/h |

## World Tour challenges

Choose **Hell** or **Hell Plus**. Keep the standalone Burnout Hell Mod disabled while using either preset.

- **Hell** brings Chrome4fan4's original 90 sets of medal goals into this collection.
- **Hell Plus** tightens score and time targets. In Race, Eliminator and Grand Prix, it also slows rating gains to 85% of normal at OK, 75% at Good and 65% at Great. You still race for position.

## Reporting a bug

Tell me your PCSX2 version, game CRC, enabled patches, event, track and car. Include what happened, what you expected and whether it still happens after a fresh boot. A short clip helps a lot, especially for traffic and AI issues.

## Credits

A lot of what you see here comes from other members of the Burnout community. Some patches were adapted to work together. Credit for the original work belongs to the people below. Please check out their projects and show them some love.

| Creator | Contribution |
| --- | --- |
| [Tri21692](https://github.com/Tri21692) | Harder AI  |
| [Chrome4fan4](https://github.com/Chrome4fan4) | Burnout Hell mod, Hell pplus and Startup Movie Skip  |
| [Nehalem](https://github.com/Nahelam) | Single Event Mod, third-person rear view, visual options, props and other included patches |
| [ScottyFoxes](https://github.com/ScottyFoxes) | Boost Overheat Mechanic and the suggestion for AI Only damage |
| SuperType1/remco | 60 FPS patches |
| 26"DubRims | Disable Traffic Check |
| Jack and Vee | Startup Movie Skip |

I used AI assistance to understand parts of the game's code and develop several patches. Some features are still experimental. If you find a combination that makes Revenge more fun, I'd love to hear what you're running.
