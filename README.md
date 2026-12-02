# Tsurugi (Muramasa-style power armor) – Forge 1.20.1 + NeoForge 1.21.1

Two sibling projects with identical gameplay:

- `tsurugi-forge-1.20.1/` – Forge 47.3.0, Java 17, ForgeGradle 6
- `tsurugi-neoforge-1.21.1/` – NeoForge 21.1.172, Java 21, ModDevGradle

## Build

```
cd tsurugi-forge-1.20.1      # or tsurugi-neoforge-1.21.1
gradle wrapper --gradle-version 8.8   # once, if you have no wrapper
./gradlew build               # jar ends up in build/libs/
./gradlew runClient           # to test
```

**Not compiled yet.** I had no network access, so neither project has been built or run.
Expect to fix a few API mismatches. The plugin versions (`net.neoforged.moddev` 1.0.21,
NeoForge 21.1.172) may also need bumping to current ones.

## Gameplay

**Crafting**
- **Tsurugi Core**: 4 iron ingots (corners), 4 redstone (edges), 1 diamond (center).
- **Tsurugi Briefcase (Mass-Produced)**: the core surrounded by 8 leather. The briefcase is the item you carry and use.

**Carrying the briefcase** (anywhere in the inventory) turns on the sensors, range 40 blocks (64 when piloting).
Flagged entities get a see-through outline box, plus an action-bar summary and a chime for new threats:

| Colour | Meaning |
|---|---|
| Orange | Hostile (`Enemy` or MONSTER category, so modded mobs are included) |
| Red | Any mob targeting a player, or aggressive |
| Yellow | Acting: swinging its arm (mining/attacking, including other players and modded miners), a player who just broke a block, an Enderman carrying a block |
| Magenta | Danger: fusing creeper, lit TNT |
| Green | Passive / peaceful mobs (animals, villagers, calm neutrals), plus your own pets, allies and golems. Shown with their name, never in the action-bar summary or alerts |
| Purple | Any living entity added by another mod (not `minecraft:`), hostile or not. Turns **red** if it is targeting a player or flagged aggressive |

Your own pets, team members and player-made iron golems show as green (peaceful), never as threats.

**Keys**: `B` open Tsurugi storage, `V` call/dismiss the Tsurugi, `R` hold for flight and thrusters, `G` cycle the sensor ESP: entities through walls, entities in line of sight, chests only, off (then back to the start; default through walls), `X` hold to fire the arm cannons.

**Boarding**: right-click the briefcase, or press `V`. The suit engages and you get the Type-00 blade. Your own armour is
left exactly as it is. Disengage the same way. Suit pieces cannot be dropped, and the suit dissolves if you lose the
briefcase or die (your night vision / diagnosis settings are remembered).

**Size and camera**: a piloted player is 20% bigger (model, hitbox and camera height), so you stand taller than normal and need to crouch through 2-high gaps.

**Movement**: +50% speed, a jump of about 5.6 blocks (clears 5), and 2 blocks of step height. All of it needs power.

**Boosters**:  and four booster pods sit on the back. Whenever you are flying (gliding or thrusting), they shoot flame and smoke.

**Armor**: the Tsurugi armour is **separate from the armour you wear**. It is not in your armour slots: it is a layer drawn
over your own armour (you see your helmet, chestplate etc. under it) and you can equip any armour normally. Its defense
**stacks on top** of the real armour's: +24 armor points, +4 toughness, +0.2 knockback resistance (vanilla caps the armor
attribute at 30 points, and damage reduction at 80%). Unbreakable. You can see the four pieces in the first four slots of
Tsurugi Storage (display only). Fall damage is cut heavily (first 20 blocks free, then 25%). Wall crashes while gliding do 25% damage.

**Fire immunity**: while the suit is engaged you take no fire, lava, hot-floor or fireball damage and you don't burn. Free.

**Gliding**: jump again while airborne, or hold `R` in the air, to start gliding (the suit has its own glide, it does not need an elytra).

**Flight and thrusters**: hold `R`. On the ground you launch upward; once airborne you enter glide flight and the thrusters accelerate you in the direction you look (releasing `R` keeps you gliding). Flame, smoke and sound effects play.

**Tsurugi storage**: while the suit is engaged, a **Tsurugi Storage** button appears above the top-right of your inventory
screen (or press `B`). It opens a private 54-slot inventory (`ROWS` in `TsurugiStorage`); the first 4 slots show your Tsurugi
armour (display only), the rest are storage. A **Back to Inventory** button on that screen returns you to your normal inventory.
Free: no hunger cost. Contents are saved with the player, survive logout/respawn, and drop on death unless `keepInventory` is on.
It closes when the suit is dismissed; suit items can't be stored in it.

**Diagnosis**: say `run diagnosis on` / `run diagnosis off` in chat. While it is on and the suit is engaged, the Tsurugi keeps
scanning you for every harmful effect (blindness, poison, slowness, wither, hunger, nausea, weakness, mining fatigue, levitation,
darkness, unluck, plus harmful modded effects) and removes them the moment they land, reporting in chat what it cleared. Turning
it on also does one detailed sweep. Free: no hunger cost. Neutral effects such as Bad Omen are left alone. `run diagnosis` on its
own shows whether it is on. The setting is remembered.

**Night vision**: say `run nightvision on` / `run nightvision off`. While it is on and the suit is engaged you have night vision
(no particles, no icon, no flicker). Free: no hunger cost. Night vision from a potion is never removed by it. The setting is remembered.

**Names and player boxes**: every ESP box shows the entity's name on top, drawn over blocks. While you carry the briefcase, every other player on screen also gets a continuous blue box (plus the usual flag colour inside it if they are doing something).

**Locate**: type `locate X Y` in chat while suited (no slash). `X` is `feature`, `jigsaw`, `template` or `structure` (as in `/place`), or `poi` (as in `/locate poi`), `Y` is an id of that kind, vanilla or modded, e.g. `locate structure minecraft:stronghold`. Free: no hunger cost. Click the coordinates in the reply to copy them.
- `structure`: the real nearest one (same search as `/locate structure`, 100 chunks).
- `jigsaw`: nearest structure that uses that template pool, directly or through its jigsaw connections.
- `template`: nearest structure that can contain that template (via the pools it is in, or the structure named by its folder).
- `poi`: nearest point of interest of that type (villager workstations, beds, bells, nether portals...), same as `/locate poi`, within 256 blocks. Modded POI types work too.
- `feature`: nearest biome that can generate it (features have no stored positions). Accepts configured or placed feature ids.
- The pool/template index is built the first time a jigsaw or template lookup runs, so that first one can pause briefly on big modpacks.

**Chat autocomplete**: after typing `locate ` a box above the chat bar lists the kinds, and after the kind it lists matching ids (modded ones too). `Tab` completes the highlighted entry, `Up`/`Down` move the highlight. Only active while you carry the briefcase.

**Power**: runs on your hunger bar.
- Wearing the suit: 0.002 exhaustion per tick, which is about 0.6 hunger per minute.
- Gliding: 0.15 exhaustion per second.
- Slash: free (no hunger cost, including the blocks it cuts).
- Storage, diagnosis, night vision, fire immunity and locate: free.
- Arm cannons: 0.15 exhaustion per shot.
- Thruster: 0.02 exhaustion per tick (about 6 hunger per minute of continuous boosting).
- Below 5 hunger points, the thruster, slash and flight shut down. This protects you from starving.
  Armor stays on, and the blade behaves as a normal heavy sword.
- Creative mode is free.

Balance constants are at the top of `TsurugiSuit` and `SlashHandler`.

## Known limitations

- Cannon tracers and booster exhaust ignore the Particles video setting (they show on Minimal). Exhaust within 3.5 blocks of the camera is culled so it never fills the screen.
- Textures are generated placeholders: pixel-art icons and a procedural armor skin.
- Gliding shows no wings: the suit's glide is its own, so the vanilla elytra model is not drawn.
- The Tsurugi armour is drawn slightly larger over real armour so the two don't overlap; the textures are still placeholders.
- Slash direction comes from client mouse movement and is trusted by the server.
- Config uses constants, not config files.

## Extra reworks
- **Tsurugi armour slots**: the storage screen now has four armour slots (helm, frame, greaves, sabatons) to the left of the storage panel. They are display only. "Back to Inventory" sits beside the panel.
- **Glide**: the jump that leaves the ground no longer counts as the second press, so a single tap of jump no longer starts a glide. Press jump again while airborne to glide.
- **Bullets ignite**: arm cannon hits set the target on fire for 5 seconds (not fire-immune mobs).
- **No armour cap**: the armour (30) and toughness (20) attribute maximums are lifted, and vanilla's 80% damage-reduction clamp is removed, so armour above 20 keeps reducing damage. Reduction still can't pass 100% (damage never goes negative). This affects every living entity.

## Flight rework
- **Boosters**: diving is no longer capped at a constant rate. Thrust no longer limits downward speed, so gravity keeps accelerating you (terminal speed 4 blocks/tick). Glide boosting keeps your current speed when you look downwards.
- **Blade damage**: normal swing 20, swing while flying 30, downward strike while flying 50.
- **Flight camera**: while flying (boosting airborne, or gliding) mouse up/down turns the camera through a full 360 (loops), the scroll wheel rolls it, and the roll eases back to level when you stop scrolling. Your body leans and rolls with it (own view). Leaving flight restores the normal camera at once.

## Fixes
- Flight camera: looping past straight up/down no longer stalls at the vanilla pitch clamp.
- Bullets now ignite the target before the hit lands, so animals killed by a bullet drop cooked food (modded animals too, via a smelting fallback).

## Flight orientation fixes
- Other players now see your loops, lean and roll while you fly.
- Boosting into the floor no longer launches you upwards, and flight mode stays on while the boost key is held, so touching the floor or ceiling doesn't snap the camera or body. The same applies to ceilings: flight mode stays on and nothing snaps.
- Any blade strike while flying and looking downwards is a 50-damage dive strike.

## Flight camera lock
- The flight camera now stays on from take-off until you land (not just while the key is held), is applied after every other camera change, and ignores the server's position corrections when you hit a ceiling or floor, which is what used to flip the view.

- Gliding pose: the vanilla velocity-vs-view body spin is cancelled while flying, which fixes the upside-down crawl when ramming ceilings.

- Flight camera: server rollbacks while jammed against a ceiling (stale pitch) are no longer mistaken for mouse movement.

## New flight system
Flight no longer uses Minecraft's elytra / fall-flying state, so vanilla can't fight it (no elytra pose, no hitbox change, no vanilla glide checks). It uses elytra-style physics instead: dive to build speed, pull up to turn it into height, drag and gravity.
- Start: press jump again in the air, or hold the boost key while airborne. End: landing, water, or no power.
- Boost: thrust along your view up to a set speed (a dive can be faster). WASD doesn't steer; your view does.
- The body pose, camera loops and roll, other players' view and the boost flames all work from this state.

- Flight hitbox: while flying the hitbox shrinks to 0.6 x 0.6 (client and server both use it), so you fit through 1-wide shafts. The model is drawn centred on it.

- Flight collision: while flying only a head-sized box around the camera collides; the rest of the body passes through blocks, so uneven walls can't snag you. Boosting near the ground keeps you in flight (you skim along the floor and don't stand up); touching down while not boosting lands you.

## Slower flight and crash landings
- Flight is slower so chunks can keep up: thruster cruise 1.4 blocks/tick (28 blocks/s), top dive speed 2.5 blocks/tick (50 blocks/s). The constants `BOOST_SPEED` and `MAX_SPEED` at the top of `client/Flight.java` change this.
- Hitting the ground while flying at 1.0 blocks/tick or more straight down is a crash: you take damage ((speed - 1) x 10, bypassing armour), flight ends, and the block you hit explodes into a ring and burst of its own particles with a dust puff and its break sound. Skimming along the ground, or landing gently, is still safe.

## Whitelist command, vessels and souls
- `whitelist blocks <block> <true|false>` in chat (briefcase in your inventory). false stops that block being picked up while suited, true allows it again. Typing the block shows a suggestion box above the chat bar (every block with an item, modded ones included); Tab completes, Up/Down move, and after the block it suggests true / false.
- While the whitelist is not empty and the suit is on, you only pick up block items that are on it; other blocks stay on the ground. Non-block items are never affected. The list is saved per player and survives death.
- Tsurugi vessel: shapeless recipe, tsurugi core + iron helmet + chestplate + leggings + boots.
- Right-click an adult villager with an empty vessel: it dons the Tsurugi (consumes the vessel). Armed villagers can be leashed with a lead, and can't be hurt by fire or drowning.
- Boiling: lead an armed villager into water where a 5x5 square of water has a magma block directly under every block of it. After 30 seconds standing in it the villager is merged into the vessel and a Tsurugi vessel with a soul in it floats up (the tooltip says so). Leaving the pool makes the progress drain back.
- The soul vessel can be placed. Right-click it while holding a briefcase (either hand): the vessel disappears and the briefcase is marked as holding a soul (shown in its tooltip). An empty vessel says it has no soul.
- A soul in the briefcase is only recorded for now. It doesn't gate anything yet (reserved for the upcoming blacksmith NPCs, which are not in this version).

## Flight body fix
- While flying the body always faces where the camera looks (vanilla turned it towards the movement direction, which could be 90 degrees off), and the limbs no longer swing like a swimmer.

## Two briefcases, visible armed villagers
- Briefcase (Assigned to a Tsurugi) is the one that enables the suit, commands and sensors. It no longer has a recipe: you get it by assigning a briefcase to a soul vessel (it is still in the creative tab).
- Briefcase (Not Assigned) is the craftable one (leather ring around a core, the old briefcase recipe). It does nothing by itself. Right-click a placed vessel that has a soul in it (either hand): the vessel disappears and the briefcase becomes the assigned one. On an empty vessel it only tells you a soul is needed.
- A villager that dons the Tsurugi is now visibly armoured: it gets the Tsurugi helmet, chest piece, leggings and boots (drawn by a villager armour layer; the armour never drops).

## Whitelist fix
- `whitelist blocks <block> <true|false>`: false = this block is not picked up while suited, true = it is picked up again (the default). Everything not set to false is picked up as normal.

## Fixes
- Flight body: vanilla's swim lean no longer stacks on the suit's lean, so the body follows your pitch (parallel to your view).
- Briefcase (Not Assigned) now costs 8 leather (ring, empty centre); no tsurugi core.
- Flight: the vanilla swim amount is zeroed every frame while flying, so the arms stay normal instead of stroking.

## Chase assist, faster cannons, hungrier flight
- Chase assist: while flying, if your crosshair is near (within about 30 degrees, up to 200 blocks) another player who is moving away from you, your thruster speed and top speed are 2x the normal ones (2.8 and 5 blocks/tick). If they are not moving away, you keep the normal speeds. Constants at the top of `client/Flight.java`.
- Cannons fire every 2 ticks (10 shots/s, was 4/s). Each shot costs 0.18 exhaustion, so continuous fire costs 1.8/s, three times before.
- Flying costs twice the hunger: gliding 0.3 exhaustion/s (was 0.15), thrusters 0.04/tick (was 0.02).

- Cannons now fire every 3 ticks (6.7 shots/s) and each shot costs 0.6 exhaustion, so continuous fire costs 4 exhaustion/s = 1 hunger point per second.
- Each shot now costs 1.8 exhaustion: continuous fire costs 12 exhaustion/s = 3 hunger points per second.

## Visor, directional boost, speed damage
- The Tsurugi helmet has a see-through glass visor: you can see the player's head inside it (also on villagers). The visor is the translucent patch in `tsurugi_layer_1.png`, on the front of both helmet layers.
- Boost speed depends on direction: normal when level, down to half speed straight up (scales with the angle, and speed above that bleeds off while climbing), up to 1.75x straight down. Constants `ASCENT_PENALTY` / `DESCENT_BONUS` in `client/Flight.java`.
- Slash damage while flying scales with your speed: 20 at a standstill up to 70 at 2.5 blocks/tick or more (`MAX_DAMAGE`, `MAX_SPEED_FOR_DAMAGE` in `SlashHandler`). On the ground it stays 20. This replaces the old flat 30 / 50 for flying and diving swings.
- Chase boost is now 2x (was 2.5x).
