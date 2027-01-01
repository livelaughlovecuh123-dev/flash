# Speed Force (stage 6) - NeoForge 1.21.1

## Build
1. Install JDK 21.
2. Run `./gradlew build` (Windows: `gradlew.bat build`). The first build downloads Minecraft and takes a while.
3. Copy `build/libs/speedforce-0.6.0.jar` into your `mods` folder (NeoForge 21.1). In multiplayer, install it on server and clients.
   To try it from source instead: `./gradlew runClient`.

## Play
- Craft the Charged Serum (lightning rod on top; redstone block, glass bottle, redstone block; glowstone below),
  or use `/speedforce level 3` with cheats on.
- Right-click the serum, press **V**, then sprint. **B** cycles speed level.
- Keep sprinting into a wall to run up it. Sprint onto water to run across it; sneak to sink.
- Level 2 unlocks after 2,000 blocks run, level 3 after 8,000.

## Combat (powers must be on)
- **G** selects an ability, **R** uses it.
- Lightning throw (level 1), rapid strike and lightning shield (level 2), Speed Force blast (level 3).
- Melee hits grow stronger with momentum (up to 3x). Projectiles miss you while powers are on, for 4 energy each.

## Advanced movement
- **H** (level 2): phase for 3 seconds through wood, stone, glass and doors. Floors stay solid.
- Ceiling run: at speed, hold **jump** and forward under a ceiling (up to 3 seconds).
- Tornado (level 2): run two fast, tight laps in the same direction.
- **Z**: carry or set down a nearby player or villager. A rider can sneak to get off.

## Time (24 block radius; press the same key again to restore)
- **J** (level 2): slow mobs, projectiles and items to one fifth speed.
- **K** (level 3): freeze them. Other players are heavily slowed instead.
- Redstone, fluids, furnaces and the day cycle carry on as normal.

## The Speed Force
- Back up your world first; Minecraft may warn that custom dimensions are experimental.
- Near top speed, press **N** to breach in. Press **N** inside (no speed needed) to return to your exact spot.
- Energy recharges quickly there. Find Charged Veins (Speed Crystals), spires, rings and ruins with chests.
- Four crystals around a glass bottle make an Energy Capsule (full recharge).

## Status
This code has not been compiled or played yet. Send the first error in the build output if it fails.
## Suit
Craft each piece from the matching leather armor, 2 redstone and 1 gold ingot (shapeless).
The full set halves the energy cost of running.

## Building without installing Java
Upload this folder's contents to a GitHub repository (including `.github`). Open the Actions tab,
wait for the build, and download `speedforce-jar`.
