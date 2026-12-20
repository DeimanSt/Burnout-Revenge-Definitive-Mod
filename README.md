# Burnout Re-Balanced

I've been playing *Burnout Revenge* since I was a kid, and I still love it. But the more I played, the more I noticed how much I could get away with compared to the other drivers.

Take traffic checking, for example. If a car's in my way, I can just send it flying into the guy ahead of me. It's fun, especially in Traffic Attack, but I missed having to look for a gap at 200 mph like I did in *Burnout 3: Takedown*.

That's why I started Re-Balanced. I wanted to see how much of that tension I could bring back while keeping the things I like about *Revenge*. It's a work in progress for the PS2 version running on PCSX2. The [patch file](./SLUS-21242_D224D348.pnach) has 18 options, so you can try my changes on their own or mix them with the community mods I use.

## What I worked on

### Rival wrecks are now a hazard

Just like in *Burnout 3: Takedown*, hitting a rival's wreck can now take you out, regardless of who caused the crash.
This was already possible in local multiplayer, so I decided to bring it back to single player as well.

### Keeping the damage after a crash

I always liked seeing how little of my car was left by the end of a Road Rage event. I wanted to finish a regular race like that too.

Getting the damage to stick was only half the problem. In one of my early tests, the game remembered *everything*, including which wheels I'd lost. Lose one and the car would spin in circles. Lose all four in a Crashbreaker and I'd sink through the road.

I used the PCSX2 debugger to track what the game changed during a crash and what it reset when I respawned. With **Progressive Vehicle Damage**, the wheels can still fly off during a wreck. You get them back when you respawn and the burn marks clear up, but the dents and missing panels stay. If you lose your hood on lap one, you can cross the finish line without it.

### Making traffic checking depend on the event

**26"DubRims** wrote the original code to disable traffic checking. I added the checks for each game mode because I wanted to dodge traffic in a race and still be able to plow through it in Traffic Attack.

You'll find it under **Disable Traffic Check - Regular modes only**. There's still an issue when switching events, which I've noted below.

## Mods I used and who made them

These are the other patches I included in the file. Thanks to everyone who shared their work.

### [Burnout Revenge Nuzlocke](https://github.com/Tri21692/BurnoutRevengeNuzlocke) by Tri21692

I used **Harder AI Insane** for the faster, more aggressive rivals. It's just the AI preset, so you can race against them without playing by the Nuzlocke rules.

### [Boost Overheat mechanic](https://github.com/ScottyFoxes/Revenge-Codes/blob/main/Boost%20Overheat%20mechanic) by ScottyFoxes

I like this one because it gives me a reason to let go of the boost button even when I've got plenty left. Keep an eye on the temperature bar. When you hear the warning beep, give the car a chance to cool down or it'll blow up.

### [PS2 Game Mods for Burnout Revenge](https://github.com/Nahelam/PS2-Game-Mods/tree/main/Burnout%20Revenge) by Nehalem

I used the **Single Event Mod** a lot while testing. It lets you set up an event straight from the menu. It replaces Multiplayer while it's enabled, so switch it off if you want to play with a friend.

I also included these patches by Nehalem ([Nahelam on GitHub](https://github.com/Nahelam/PS2-Game-Mods)).

- **Third person rear view** keeps the chase camera when you look back.
- **Crash mode vehicles always available** lets you drive Crash vehicles in other events.
- **Props** has separate options for World Tour Road Rage, Multiplayer/Single Event Road Rage and Traffic Attack. **Props Air Fix** stops the game from awarding airtime when you drive into props.
- **Force LOD → Keep reflections** keeps reflections visible on distant race cars. **Traffic → No out of range removal** keeps crashing traffic from disappearing when it gets too far away.
- **Falling car parts while driving (takedowns & traffic checks)** and **Extra particles while driving** let you see more of the debris and effects while you're still driving.

### [60 FPS patches](https://raw.githubusercontent.com/PCSX2/pcsx2_patches/main/patches/SLUS-21242_D224D348.pnach) by SuperType1/remco

I included **60 FPS Menus** and **60 FPS Crashes & Crash Mode**. You can enable them separately.

## Installation

You'll need PCSX2 and the NTSC-U version of *Burnout Revenge* for PS2 (serial `SLUS-21242`, CRC `D224D348`).

1. Open [SLUS-21242_D224D348.pnach](./SLUS-21242_D224D348.pnach) on GitHub and click **Download raw file**.
2. Put it in your PCSX2 `patches` folder. Back up any file with the same name first.
3. Open **Documents → PCSX2 → Patches**, disable older copies of the same patches and choose the ones you want.
4. Start the game without loading an old save state.

If you're curious about what I changed, try a Race with just **Fix Taken Out** and **Progressive Vehicle Damage** first. Then run the same track with traffic checking disabled.

## Which modes do the three main patches affect?

**On** means the patch applies if you've enabled it. **Stock** means the game should keep its original behavior.

| Mode | Progressive damage | Crash on rival wrecks | Disable traffic checking |
| --- | :---: | :---: | :---: |
| Race | On | On | On |
| Road Rage | Stock | On | On |
| Traffic Attack | On | Stock | Stock¹ |
| Burning Lap | On | On | On |
| Eliminator | On | On | On |
| Crash | Stock | Stock | Stock |

## What's next?

Cooking things 👀

If something goes wrong, let me know which track and car you were using, your PCSX2 version and which patches you had on. If it happened after switching events, tell me which event you played first. That helps me reproduce it.
