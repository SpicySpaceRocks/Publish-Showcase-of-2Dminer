# Description drafts

Copy for applications and for a future Steam page. Counts were checked against the text below. Nothing here depends on unfinished systems.

Steam link, when it exists, replaces the placeholder in `README.md`.

## One-liner

109 characters.

> Cut a heat-limited laser through a seeded asteroid belt, process the stone, and drift to the next named rock.

## Short paragraph

58 words.

> 2D MINER is a sci-fi digging game. A laser that overheats cuts into an asteroid. Stone and ore go into a portable processor, which pays iron, gold, silver, and uranium for a stronger beam, tougher gear, and a better jetpack. Step off the rim and you drift until the next rock catches you. What you dig stays dug.

## Long paragraph

131 words.

> 2D MINER is a sci-fi digging game set on a belt of asteroids, worked one rock at a time. A mouse-aimed laser cuts the ground tile by tile, but it overheats, so every cut is a choice. Go deeper and the rock gets tougher, gravity pulls harder, and the veins shift from iron to gold, silver and uranium, until magma can send you back to your landing cut. Feed stone into your portable processor to earn ore, then spend it on a stronger beam, longer range, better heat capacity, a helmet, boots and a stronger jetpack. When a rock is tapped out, step off the rim and steer through space to the next named asteroid. Every hole you dig stays dug. Version 0.19 is playable now, ahead of a Steam page.

## Facts verified from this repo

Checked against `project.godot`, the scenes, the scripts, the level data, and a live Godot 4.7 run. Planned items are called out so they are not described as shipping.

- The project name is `2D MINER`. `application/config/version` is `0.19`. The main menu label is filled from that version. The feature tag is Godot 4.7, Forward Plus. The binary used for the shots reported `4.7.stable.official`.
- The boot scene is the main menu. Start and Load enter the world scene. Start uses the first empty save slot, or asks you to replace one when all three are full.
- Input map: jump on Space, jetpack on Shift, move on A/D and the arrows, up/down on W/S and the arrows (used in space), mine on left mouse, hotbar on 1–5, inventory on Tab, item counts on H, interact on E, map on M. Pause and cancel use Godot's default Esc (`ui_cancel`).
- Laser dig damage on the player scene is 160 per second. Base tile hit points are 80, plus 68 per depth layer. Unfinished damage is kept for 5 seconds. Laser range starts at 5 tiles. The heat bar drains while firing, locks for 2.5 seconds when empty, then refills. The aim cursor lerps from a cool color to a hot color with that heat and shakes while the beam is on.
- Host rock yields more stone with depth. Vein tiles yield one ore. The catalog is stone (raw), iron, gold, silver, uranium (processed). Uranium's icon is the ruby item and its tile is the diamond stone texture, marked in code as a stand-in.
- Ore depth gates: iron from depth 8, gold from 24 (or 14 when belt richness is at least 1), silver from 80 (or 40 at richness 2), uranium from 140 (or 70 at richness 3). A roll past the unlocked tier falls back to the richest ore that depth allows.
- Magma can appear from depth 48. Contact damage is 22 per second. Breaking magma deals 28 before armor. Armor reduces damage with a cap of 75 percent. At 0 health the player respawns at the landing position, health is refilled, and a death is recorded.
- Oxygen is stored, shown on the HUD and the inventory portrait, saved, and increased by 20 per helmet level. No system subtracts it.
- Jetpack fuel starts at 100, drains at 35 per second while held, recharges at 55 on the ground and 12 in the air. Helmet, boots, and jetpack upgrades change armor, oxygen max, move speed, acceleration, jump, fuel, and thrust. Laser upgrades add damage, range, and heat capacity.
- The processor's loot weights are iron 60, gold 25, silver 12, uranium 3. Deposit rate ramps from 2 to 14 stone per second while E is held.
- The belt id list is asteroid A, asteroid B, and belt 0 through belt 8 (11 rocks). A and B use the 8,400 × 2,400 default and world seeds 11 and 22. Further rocks get a seeded size: width 3,200–6,799 tiles, height 1,000–2,099. Presentation names are chosen from two fixed word lists and the belt seed. The default belt seed constant is 481516; a new game rolls a seed and saves it.
- Chunk size on these levels is 32. The streamer loads one chunk per frame with a one-chunk margin. Tile world scale is 0.125, so a 128px tile is 16px in the world. Camera zoom on the player starts at 3.5 and clamps between 1.5 and 6.
- Cave generation builds pit-and-root tunnels from the asteroid seed, including a home pit beside the spawn. Spawn also carves a small air cut (5 by 5 cells) so you start in a notch in the crust.
- Space transit unloads the current rock, keeps one asteroid resident, and fades between bodies. Travel writes a save.
- Save version is 2. There are 3 slots under the user save directory. A legacy single-file save is migrated into slot 1. Pause resume, the trip back to the menu, and asteroid transitions call the save.
- Collections rows are distance in tiles, asteroids visited, tiles broken, upgrades bought, deaths, kills, and per-material mined totals. `record_kill` exists and nothing in gameplay calls it.
- High scores use the shared "coming soon" menu and the body text "High scores are not wired up yet." Hyperlinks is a disabled button. The Ship nav button is disabled and has no script hook. Mining specials Area Blast, Pierce Beam, and Spark Trail have `ready` set false.
- Options scene: master, music, and button volume; hover and press sound pickers; mouse sensitivity; fullscreen; resolutions 1280×720 and 1920×1080.
- Music library: one menu stream and three gameplay streams, crossfaded over about one second. UI sounds and a laser shot are wired.
- Window mode in project settings is exclusive fullscreen. Clear color is a near-black blue. 2D texture filter default is nearest.
- Art licenses present in the repo: Kenney voxel pack, CC0; Matt Walkden Space Runner pack, CC0. No game-level license file and no Steam app id are in the repo.
- The shots in `media/` are from one automated play of this build: main menu, arrival on the generated name "Narrow Pocket," the laser held on the landing lip, the level map (the game reported 28 dug cells, which includes the carved landing), and the inventory afterward. The GIF is those mining frames. Rendering was OpenGL compatibility through llvmpipe, because the capture machine has no GPU. The game was not modified for the shots; a temporary harness was removed and is not in this folder.
