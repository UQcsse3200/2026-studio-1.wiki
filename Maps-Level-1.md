## Level 1: Out of the Underworld

Level 1 is divided into two connected sub-levels:

| Sub-level | Bounds | Theme | Ambient Lighting |
|------------|------------|------------|------------|
| Dungeon | Rows 0-31 | Ancient limestone catacombs, ladders, platforms, traps and vaults | `ambient_dark` (0.35) |
| Nether | Rows 32–63 | Tiered volcanic underworld with a zigzag route through four challenge rooms | `ambient_orange` (0.20) |

Players begin in the Dungeon and travel upward through the central lift shaft into the Nether before eventually reaching the exit to Level 2.

### Visual Themes

The Dungeon uses a layered backdrop consisting of:

1. Distant masonry
2. Stone arcades
3. Pillars
4. Drifting fog

The Nether uses a separate backdrop stack consisting of:

1. Void
2. Far arches
3. Columns
4. Animated drifting embers

Lighting and backdrop effects change automatically when crossing between the two sub-levels.

### Major Landmarks

| Landmark | Location |
|-----------|-----------|
| Exit tunnel | Upper-east corner of the Nether, on the top layer |
| Lava river (Phlegethon) | Lower-left Nether |
| Lift shaft | Centre of the map |
| Crust seam | Boundary between Dungeon and Nether |
| Wizard NPC | Dungeon |
| Shop NPC | Nether |
| Fire hall | Dungeon |
| Vault and key route | Dungeon |
| Nether challenge gates | Alternating sides of the first four Nether layers: right, left, right, left |

### Hazards

| Symbol | Hazard |
|---------|---------|
| `~` | River Phlegethon lava |
| `e` | Burning embers |
| `X` | Bronze spikes |
| `L` | Fire pit |
| `O` | Pit trap |

Most hazards emit dynamic lighting and flickering effects.

### Enemies

| Entity | Spawned From |
|----------|----------|
| Skeleton | `S` |
| Ranged Skeleton | `R` |
| Minotaur | `M` |
| Cerberus | `D` |
| Cyclops | `Y` |
| Centaur | `C` |

Enemy spawns are defined directly by the `entities` layer.

### NPCs

| NPC | Marker |
|-------|-------|
| Wizard | `2` |
| Shopkeeper | `*` |

### Transitions

The map contains five room transitions.

| Transition | Location | Destination |
| --- | --- | --- |
| `hounds-den-door` | Layer 1, right | Nether Hounds Den |
| `gorgon-gallery-door` | Layer 2, left | Nether Gorgon Gallery |
| `minotaur-labyrinth-door` | Layer 3, right | Nether Minotaur Labyrinth |
| `shades-barracks-door` | Layer 4, left | Nether Shades Barracks |
| `nether-gate-to-room2` | Layer 5 (top), right | Level 2 |

The four eastern Nether gates act as optional challenge rooms, while the north-west exit gate advances the player to Level 2.

### Intended Progression

1. Spawn in the Dungeon.
2. Explore the catacombs while collecting loot and defeating skeletons.
3. Traverse the traps, fire pits, spikes and platform sections.
4. Reach the central lift shaft.
5. Cross the crust seam into the Nether.
6. Cross the first Nether layer to the right and enter Hounds Den.
7. Leave Hounds Den on the second layer, then cross left to Gorgon Gallery.
8. Leave Gorgon Gallery on the third layer, then cross right to Minotaur Labyrinth.
9. Leave Minotaur Labyrinth on the fourth layer, then cross left to Shades Barracks.
10. Leave Shades Barracks on the fifth (top) layer.
11. Cross the top layer to the right and enter the gate to Level 2.