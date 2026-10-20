## Level 1: Out of the Underworld

Level 1 is a **56 × 64 tile** map (tile size `0.5` → 28 × 32 world units) loaded from `maps/level1-greek.json`. It is split into two stacked sub-levels joined by a central lift, plus four Nether challenge rooms that are loaded as separate maps.

| Sub-level | Bounds (tile y) | Theme | Ambient lighting |
|---|---|---|---|
| Dungeon | y 0–31 | Limestone catacombs on three floors, with ladders, wooden and marble platforms and bronze traps | `ambient_dark` (0.35) |
| Nether | y 32–63 | Volcanic underworld: four sealed cavern layers stacked under an exit tunnel | `ambient_orange` (0.20) |

The player always carries a `resinous_torch` light (radius 3.5). Each sub-level's ambient light overrides the map default (`ambient_light` 0.25).

<div align="center">
  <img width="520" alt="Level 1 full map" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-overview.png" />
  <img width="520" alt="Level 1 annotated map" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-overview-annotated.png" />
  <br/>
  <sub>Left: the full map as authored. Right: annotated with sub-levels, floors, the lift, room doors and spawn markers (letters match the <code>entities</code> legend below).</sub>
</div>

### Map file structure

| Key | Purpose |
|---|---|
| `legend` | 63 tile symbols, each with `type` (`WALL`, `FLOOR`, `PLATFORM`, `HAZARD`, `LADDER`, `DECORATIVE`) and a `texture`. Light-emitting tiles also set `light`, `lightColour`, `lightRadius` and `flicker`. |
| `entityLegend` | Spawn markers for the player, enemies, loot and NPCs. |
| `layers` | `background` (empty), `terrain` (collision and art), `foreground` (props drawn over terrain, no collision) and `entities` (spawn markers only). Rows are written top-down and flipped by the loader, so **y = 0 is the bottom row**. |
| `backdrops` | One parallax stack per sub-level id (`dungeon`, `nether`). |
| `subLevels` | Bounds, door, destination and title for the Dungeon and Nether. |
| `transitions` | Four challenge-room doors plus the exit to Level 2. |

Collision comes from the `terrain` layer. Neighbouring solid tiles are merged into rectangles, `PLATFORM` rows become platform colliders, and every `HAZARD` tile gets a damage sensor (10 damage per hit, with a 500 ms cooldown).

<div align="center">
  <img width="520" alt="Level 1 collision view" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-collision.png" />
  <br/>
  <sub>Collision view: grey = wall, green = floor, blue = platform, red = hazard, orange = ladder.</sub>
</div>

### Visual themes (parallax backdrops)

| Dungeon layer | Scroll | | Nether layer | Scroll |
|---|---|---|---|---|
| `0-back` distant masonry | 0.05 | | `0-void` | 0 (static) |
| `1-arcade` stone arcades | 0.20 | | `1-far-arches` | 0.18 |
| `2-pillars` | 0.45 | | `2-columns` | 0.40 |
| `3-fog` (drifts x 0.15) | 0.60 | | `3-embers-loop` (drifts x 0.10, y 0.45) | 0.90 |

The backdrop and ambient light change automatically when the player crosses into the other sub-level.

<div align="center">
  <img width="700" alt="Dungeon backdrop layers" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-backdrop-dungeon.png" />
  <img width="700" alt="Nether backdrop layers" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-backdrop-nether.png" />
</div>

### Tile set

**Dungeon terrain**

| Symbol | Tile | Type |
|---|---|---|
| `W` `w` `m` | Limestone wall / cracked / mossy | WALL |
| `F` | Limestone floor | FLOOR |
| `M` | Marble floor | FLOOR |
| `P` | Marble platform | PLATFORM |
| `p` | Wooden platform | PLATFORM |
| `l` | Wooden ladder | LADDER |
| `r` | Bronze ladder (lift shaft) | LADDER |
| `i` | Lift cable | DECORATIVE |
| `D` | Meander frieze | DECORATIVE |
| `X` | Bronze spikes | HAZARD |
| `L` | Fire pit | HAZARD (fire glow) |

<div align="center">
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-wall-limestone.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-wall-limestone-cracked.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-wall-limestone-mossy.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-floor-limestone.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-floor-marble.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-platform-marble.png" />
  <br/>
  <sub><code>W</code> wall · <code>w</code> cracked · <code>m</code> mossy · <code>F</code> limestone floor · <code>M</code> marble floor · <code>P</code> marble platform</sub>
</div>
<div align="center">
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-platform-wood.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-ladder-wood.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-ladder-bronze.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-hazard-spikes-bronze.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-hazard-firepit.png" />
  <br/>
  <sub><code>p</code> wooden platform · <code>l</code> wooden ladder · <code>r</code> bronze ladder · <code>X</code> spikes · <code>L</code> fire pit</sub>
</div>

**Nether terrain**

| Symbol | Tile | Type |
|---|---|---|
| `#` `V` | Cavern rock / veined rock | WALL |
| `^` | Cavern ceiling | WALL |
| `_` | Ash floor | FLOOR |
| `%` | Sulfur floor | FLOOR |
| `-` | Basalt ledge | PLATFORM |
| `C` | Crust seam (Dungeon/Nether boundary) | WALL |
| `T` / `t` / `s` | Tunnel wall / floor / step | WALL / FLOOR / PLATFORM |
| `u` | Tunnel backdrop | DECORATIVE |
| `~` | River Phlegethon lava | HAZARD (`lava_glow`, radius 1.1) |
| `e` | Burning embers | HAZARD (`lava_glow`, radius 0.8) |

<div align="center">
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-cavern-rock.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-cavern-ceiling.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-cavern-floor-ash.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-cavern-floor-sulfur.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-ledge-basalt.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-crust-seam.png" />
  <br/>
  <sub><code>#</code> rock · <code>^</code> ceiling · <code>_</code> ash floor · <code>%</code> sulfur floor · <code>-</code> basalt ledge · <code>C</code> crust seam</sub>
</div>
<div align="center">
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-river-phlegethon.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-hazard-embers.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-tunnel-wall.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-tunnel-floor.png" />
  <img width="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/tiles/level1-tile-tunnel-step.png" />
  <br/>
  <sub><code>~</code> Phlegethon · <code>e</code> embers · <code>T</code> tunnel wall · <code>t</code> tunnel floor · <code>s</code> tunnel step</sub>
</div>

> The legend also defines `=` (bone ledge) and `O` (pit trap), but neither is placed in the current map.

**Foreground props.** About 35 decorative symbols (oil lamps, tripods, stalactites, columns, urns, amphorae, items, the lift car and winch, and the exit gate) are placed on the `foreground` layer and have no collision. Oil lamps (`A`), tripods (`+`), flame jets (`k`) and ember vents (`?`) also emit flickering point lights. The flame jet and swinging blade are decoration only and deal no damage.

<div align="center">
  <img width="700" alt="Level 1 decorative tiles" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-decor-sheet.png" />
</div>

### The central lift (Dungeon ↔ Nether)

The lift shaft runs up x 26–27 from Dungeon floor 3 (y 22) through the crust seam into Nether layer 1. Standing at the lift shows a travel prompt. Pressing **E** starts a locked, automatic 1.4 s ride (`SubLevelTravelComponent`). It lands the player beside the shaft in the Nether, switches the backdrop and lighting, and shows the `DUNGEON` / `NETHER` sub-level title. The lift only works while the player is in Level 1.

<div align="center">
  <img width="420" alt="Lift parts" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-lift-parts.png" />
  <img width="320" alt="Gates" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/level1-gates.png" />
  <br/>
  <sub>Lift shaft, car, cable and winch · Tartarus gate (challenge-room doors), exit gate, bronze gate</sub>
</div>

### Layout and landmarks

| Area | Tile y | Contents |
|---|---|---|
| Dungeon floor 1 (spawn) | 2–7 | Player spawn (4, 3); spikes at x 19–22 and 31–34; ladders up at x 6 and x 46 |
| Dungeon floor 2 | 12–17 | **Shopkeeper** at (43, 14); spikes x 8–11; fire pit x 28–31; ladder up at x 30 |
| Dungeon floor 3 | 22–27 | Spikes x 48–51; **lift** at x 26–27 |
| Crust seam | 30–31 | Solid boundary between the sub-levels; the lift shaft is the only gap |
| Nether layer 1 | 34–38 | Phlegethon lavafall and pool (x 3–8); **Wizard** at (13, 34); sulfur floor; door to **Hound's Den** (right) |
| Nether layer 2 | 40–44 | Basalt ledge; door to **Gorgon's Gallery** (left) |
| Nether layer 3 | 46–50 | Door to **Minotaur's Labyrinth** (right) |
| Nether layer 4 | 52–56 | Door to **Shades' Barracks** (left) |
| Exit tunnel | 60–62 | Reached only from Shades' Barracks; exit gate to Level 2 at (52, 61) |

Each Nether floor is solid from wall to wall, so **the challenge rooms are the only way up**.

A hidden **tortoise** collectible (`level1_a`) also spawns at (52, 5) on Dungeon floor 1 unless it has already been found.

### Hazards

| Symbol | Hazard | Count | Light |
|---|---|---|---|
| `~` | River Phlegethon lava | 16 | `lava_glow` |
| `e` | Burning embers | 1 | `lava_glow` |
| `X` | Bronze spikes | 16 | none |
| `L` | Fire pit | 4 | `fire_glow` |

Every hazard deals 10 damage on contact, with a 500 ms cooldown.

### Enemies and NPCs

| Marker | Entity | Dungeon | Nether | HP / attack |
|---|---|---|---|---|
| `S` | Skeleton (melee) | 7 | 6 | 30 / 5 |
| `R` | Ranged skeleton (bow, range 8) | 1 | 3 | 20 / 5 |
| `M` | Minotaur (charge attack) | – | 2 | 55 / 5 |
| `D` | Cerberus | – | 1 | 250 / 12 |
| `2` | Wizard NPC | – | 1 | – |
| `*` | Shopkeeper NPC | 1 | – | – |

The legend also defines `Y` (Cyclops), `C` (Centaur) and `L` (loot), but none of them are placed in the main map. Because the main map has no loot markers, the game scatters **8 random loot drops** on open ground each run, using a logged random seed. The first drop is always a shield.

<div align="center">
  <img height="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/sprites/level1-skeleton.png" />
  <img height="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/sprites/level1-minotaur.png" />
  <img height="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/sprites/level1-cerberus.png" />
  <img height="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/sprites/level1-npc-wizard.png" />
  <img height="110" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/sprites/level1-npc-shop.png" />
  <br/>
  <sub>Skeleton · Minotaur · Cerberus · Wizard · Shopkeeper</sub>
</div>

### Nether challenge rooms

Each room is its own map file using Nether cavern tiles and `ambient_orange` 0.20 lighting. The player enters at (4, 2). The **BACK** door returns to the layer you came from. The **EXIT** door leads to the next layer up. Each room holds one required mini-boss for the **Glory** ending (`BossRoster`).

| Room | Size | Entry door (L1) | Exit lands on | Enemies | Loot | Mini-boss |
|---|---|---|---|---|---|---|
| Hound's Den | 56 × 20 | Layer 1, right (55, 34) | Layer 2 (50, 40) | 5 S, 3 R, 2 harpy, Cerberus | 4 | Cerberus |
| Gorgon's Gallery | 44 × 22 | Layer 2, left (2, 40) | Layer 3 (4, 46) | 4 S, 3 R, 2 harpy, Medusa | 3 | Medusa |
| Minotaur's Labyrinth | 40 × 40 | Layer 3, right (55, 46) | Layer 4 (53, 52) | 3 S, 2 R, Centaur, Minotaur | 4 | Minotaur (Centaur escort) |
| Shades' Barracks | 60 × 22 | Layer 4, left (2, 52) | Exit tunnel (4, 61) | 8 S, 4 R, Minotaur | 3 | Minotaur |

<div align="center">
  <img width="420" alt="Hound's Den" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/rooms/level1-room-hounds-den.png" />
  <img width="340" alt="Gorgon's Gallery" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/rooms/level1-room-gorgon-gallery.png" />
  <br/>
  <img width="300" alt="Minotaur's Labyrinth" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/rooms/level1-room-minotaur-labyrinth.png" />
  <img width="460" alt="Shades' Barracks" src="https://github.com/UQcsse3200/2026-studio-1/blob/main/assets/wiki/level1-images/rooms/level1-room-shades-barracks.png" />
  <br/>
  <sub>Hound's Den · Gorgon's Gallery · Minotaur's Labyrinth · Shades' Barracks</sub>
</div>

### Transitions

| Id | Location | Destination |
|---|---|---|
| `hounds-den-door` | (55, 34), 1 × 3 | `nether-hounds-den.json` |
| `gorgon-gallery-door` | (2, 40), 1 × 3 | `nether-gorgon-gallery.json` |
| `minotaur-labyrinth-door` | (55, 46), 1 × 3 | `nether-minotaur-labyrinth.json` |
| `shades-barracks-door` | (2, 52), 1 × 3 | `nether-shades-barracks.json` |
| `nether-gate-to-room2` | (52, 61), 1 × 1 | `level2.json`, spawn (2, 2) |

Doors are sensors: walking into one starts the transition.

### Intended progression

1. Spawn on Dungeon floor 1 and fight up the ladders past spikes and the fire pit. Visit the shopkeeper on floor 2.
2. Reach the lift on floor 3 and press **E** to ride up into the Nether.
3. Layer 1: pass the Phlegethon and the Wizard, then go right into **Hound's Den**.
4. Clear the den and exit onto layer 2. Go left into **Gorgon's Gallery**.
5. Exit onto layer 3. Go right into **Minotaur's Labyrinth** and climb through it.
6. Exit onto layer 4. Go left into **Shades' Barracks**.
7. Leave the barracks into the exit tunnel, walk right and enter the gate to **Level 2**.