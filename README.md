# 2D MINER

2D MINER is a sci-fi digging game set on a belt of asteroids, worked one rock at a time. A mouse-aimed laser cuts the ground tile by tile, but it overheats, so every cut is a choice. Go deeper and the rock gets tougher, gravity pulls harder, and the veins shift from iron to gold, silver and uranium, until magma can send you back to your landing cut. Feed stone into your portable processor to earn ore, then spend it on a stronger beam, longer range, better heat capacity, a helmet, boots and a stronger jetpack. When a rock is tapped out, step off the rim and steer through space to the next named asteroid. Every hole you dig stays dug. Version 0.19 is playable now, ahead of a Steam page.

The frames below are captured from that build running in Godot 4.7 at 1280×720.

The game source stays in a private repository. Access is available on request.

**Steam:** page not published yet. Link placeholder: `https://store.steampowered.com/app/0000000` (replace when the store page exists).

## Features

These are in the current build.

- **Laser mining.** Hold the left mouse button to aim a beam. Each tile has hit points that rise with depth. A hit that does not finish the tile is remembered for a few seconds, and the tile darkens while it is damaged. Breaking host rock drops more stone the deeper you are. A vein tile drops one ore.
- **Ores.** Iron, gold, silver, and uranium appear in veins. Shallow rock offers iron first. Gold, silver, and uranium show up deeper, and rocks farther along the belt unlock the richer ores sooner. Uranium still uses stand-in art.
- **Magma.** Deep pockets deal contact damage, and breaking a magma tile also hurts. Armor reduces the hit. Running out of health respawns you on the landing cut and counts a death.
- **Movement.** Run and jump on the rock, with a short coyote time and a jump buffer. Hold Shift for a jetpack that spends fuel and recharges on the ground and, more slowly, in the air. Gravity increases as you go down through depth layers. The camera zooms with the mouse wheel.
- **Space between rocks.** Leaving the asteroid drops you into a starfield. Gravity goes off, you steer the drift, and a gate brings you onto the next rock with a short landing drop. A banner shows that rock's name. Only one asteroid is loaded at a time. Terrain streams in around the camera.
- **A fixed belt of 11 rocks.** Two large authored asteroids anchor the belt (8,400 × 2,400 tiles). Nine more are built from the save's belt seed, each with a stable generated name, size, and marker color. Names in the shots, such as "Narrow Pocket," come from that seed.
- **Caves and depth layers.** Seeded pit-and-root caves open the crust, including one near where you land. Host rock art changes by depth band, and the band edges wobble instead of sitting on a straight line. A landing cut is carved where you first touch down.
- **Processor.** Hotbar slot 1 starts with a placeable processor. Put it on the ground and hold interact to feed it stone. It pays one processed ore per deposit: iron most often, then gold, silver, and uranium. Pick it back up when the slot is empty. Placed processors are saved per rock.
- **Upgrades.** Processed ore buys laser damage, range, and heat capacity (the heat sink), plus a helmet (armor and oxygen capacity), boots (speed, acceleration, and jump), and a jetpack (fuel and thrust). Costs shift from iron toward silver and uranium as the level climbs.
- **Inventory.** Tab opens a panel with the pack, the upgrade shop, and a collections tab. The pack lists stone as raw and the four ores as processed. A portrait shows health, oxygen, armor, laser damage, range, speed, and jetpack fuel.
- **Collections.** The save keeps a lifetime record: distance traveled, asteroids visited, tiles broken, upgrades bought, deaths, kills, and how much of each material you have mined. The same record is on the main menu.
- **Hotbar and ore counts.** Keys 1–5 select slots. Slot 1 is the processor. H toggles a count of what you are carrying.
- **Level map.** M opens a chart of the current rock: the asteroid ellipse, fog outside what you have explored, a dug-cell count, coordinates, and a list of rocks you have touched. The wheel zooms the chart.
- **Saves.** Three slots. A new game fills the first empty slot. If every slot is full, you choose one to replace. Each slot stores the belt seed, the rock you are on, dug cells, placed processors, inventory, upgrades, hotbar, map exploration, and the collections record. The game writes the slot when you resume from pause and when you travel to another rock. Slots can be deleted from the menu.
- **Menus and options.** Start, Load, Options, and Quit. Options cover master, music, and button volume, which hover and press sounds play, mouse sensitivity, fullscreen, and 1280×720 or 1920×1080.
- **Presentation.** A menu theme and a gameplay playlist crossfade. The laser shot is stretched to the length of the burst. Buttons have hover and press sounds. The menu uses its own cursor. In the world the aim cursor shakes and shifts from cool to hot with laser heat. Space uses a starfield shader and drifting debris.

## Planned

Visible in the project, and not finished.

- **High scores.** The menu opens a screen that says high scores are not wired up yet.
- **Hyperlinks.** The main-menu button is disabled and labeled "Hyperlinks (Soon)."
- **Ship.** The inventory nav has a Ship button, and it is disabled.
- **Mining specials.** Area Blast, Pierce Beam, and Spark Trail are listed in the shop with costs, and the buy button says "Coming Soon." Only the empty special slot is usable.
- **Oxygen drain.** Oxygen is shown and the helmet raises the maximum. Nothing spends oxygen yet.
- **Combat.** The collections log has a kills line. No enemy calls it, so it stays at zero.
- **More hotbar tools.** Slots 2 through 5 start empty. They are placeholders for later tools.
- **Uranium art.** The item icon and the tile are stand-ins until dedicated art exists.
- **HUD paint pass.** A hub template describes oxygen, health, fuel, heat, and hotbar slices for a future art swap. The running HUD uses the current gauge art.

An older portal, hazard, and end screen are still in the project and are not part of the asteroid loop.

## Controls

| Action | Input |
| --- | --- |
| Move | A / D or Left / Right |
| Jump | Space |
| Jetpack | Shift, hold |
| Steer in space | W / A / S / D or the arrow keys. Shift also thrusts up. |
| Aim | Mouse |
| Mine | Left mouse button, hold |
| Zoom | Mouse wheel. On the map, the wheel zooms the chart. |
| Hotbar | 1, 2, 3, 4, 5 |
| Place, pick up, or feed the processor | E. Hold E at a processor to deposit stone. |
| Inventory, upgrades, collections | Tab. Esc closes it. |
| Carried-ore counts | H |
| Level map | M |
| Pause | Esc |

## Tech

- Godot **4.7** (Forward Plus feature tag) and GDScript.
- 2D tile layers with chunk streaming. Chunks are 32×32 tiles. The view keeps a one-chunk margin, and one new chunk is built per frame. Tiles are 128×128 source art drawn at 1/8 scale, with nearest filtering.
- Canvas-item shaders hide seams between tiles and draw the starfield.
- The player is a 2D character body. Project settings name Jolt as the 3D physics engine; play uses the 2D solver.
- The window starts exclusive fullscreen. Stretch mode is canvas items with expand aspect, so the picture grows with the monitor. The running menu in these shots is 1280×720.
- Autoloaded systems cover saves, the resource list, the cursor, music, lifetime stats, and UI sounds.
- Tile, item, and processor art in these shots is from the Kenney voxel pack (CC0). The astronaut and the gauge art are from Matt Walkden's Space Runner pack (CC0). Cursors, shaders, and the UI theme are project-specific.

## Status and roadmap

**Now (v0.19).** You can start or load a slot, mine, place the processor, buy the stat upgrades, read collections, open the map, and travel the 11-rock belt. Digs, gear, and the map persist in the slot.

**Next.** The planned list above is the unfinished surface of the same build: high scores, hyperlinks, the ship tab, the three mining specials, oxygen drain, combat, the rest of the hotbar, uranium art, and the painted HUD. A public Steam link is still a placeholder.

## Gallery

Main menu, version label included.

![Main menu of 2D MINER, version 0.19](media/01-main-menu.png)

Arrival on a generated rock. The colored mark on the astronaut is the aim cursor. The cut in the surface is the landing the game carves.

![Landing on an asteroid named Narrow Pocket, under a starfield](media/02-arrival.png)

The laser opening the lip of that cut. The count in the corner is stone just mined. Damage numbers pop at the beam.

![Astronaut mining the asteroid surface with a green laser](media/03-mining.png)

Same moment, a short loop:

![Short loop of the mining laser cutting the surface](media/mining.gif)

The chart for that rock. "28 dug" is the landing cut plus the tiles the beam broke in this session. Scroll to zoom, M to close.

![Level map showing the asteroid ellipse and a dug count](media/04-level-map.png)

Inventory after that dig. Stone is raw. The four ores are the processed set, still empty until the processor runs.

![Inventory panel listing stone, iron, gold, silver, and uranium](media/05-inventory.png)
