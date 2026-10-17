# Map Format

How a level map file is built, what every symbol means, and how entities on a map become things in the game.

All maps live in `source/core/assets/maps/`. `template.json` in that folder is a small working map with one of everything. Copy it to start a new one.

## File structure

```json
{
  "name": "Level 1 - Out of the Underworld",
  "tileSize": 0.5,
  "backgroundTexture": "images/level1/level1-map.png",
  "legend":       { "#": { "type": "WALL", "texture": "images/level1/cavern-rock-512px.png" } },
  "entityLegend": { "P": { "type": "PLAYER" } },
  "lighting": {"ambient": {"color": ..., "intensity": ...}, "player": {"radius": ..., "color": ...}}
  "layers": {
    "background": ["..."],
    "terrain":    ["..."],
    "foreground": ["..."],
    "entities":   ["..."]
  },
  "backdrops": {"sublvl1": [...]}
  "subLevels":   [ ... ],
  "transitions": [ ... ]
}
```

| Key | Required | What it is |
|---|---|---|
| `name` | yes | Shown on the level title card and in logs. |
| `tileSize` | no | World size of one tile. Every map uses `0.5`. |
| `backgroundTexture` | no | One image stretched over the whole map, behind the tile layers. Draw it at 16 pixels per tile, so a 56 by 64 tile map needs an 896 by 1024 image. If the file does not exist yet, the map still loads and a warning is logged. |
| `legend` | yes | Tile symbols used in `background`, `terrain` and `foreground`. See [Tile legend](#tile-legend). |
| `entityLegend` | no | Symbols used in the `entities` layer. See [Entity legend](#entity-legend). |
| `layers` | yes | The grids. See [Layers](#layers). |
| `subLevels` | no | Named sections of one map, such as Level 1's dungeon and Nether. Sets the camera bounds and the title shown when crossing between them. |
| `transitions` | no | Doorways to another map. |

## Layers

Each layer is a list of strings: one string per row, one character per tile. A space is an empty tile.

| Layer | Symbols from | What it does |
|---|---|---|
| `background` | `legend` | Art drawn behind everything. No collision. |
| `terrain` | `legend` | Art the player stands on and bumps into. **This is the collision layer.** |
| `foreground` | `legend` | Art drawn in front of the terrain. No collision. |
| `entities` | `entityLegend` | Where the player, enemies and loot start. Not drawn. |

Two rules catch most mistakes:

- **Rows go top to bottom in the file, but `y = 0` is the bottom row in the game.** The loader flips the rows, so the last string in a layer is the floor.
- **`legend` and `entityLegend` are separate.** The same letter can mean one thing as a tile and another as an entity. In Level 1, `S` is the River Styx in `legend` and a skeleton in `entityLegend`.

Every layer must have the same number of rows. If the `entities` layer does not match, the map refuses to load.

## Tile legend

Each entry gives a tile `type` and a `texture`:

```json
"#": { "type": "WALL", "texture": "images/level1/cavern-rock-512px.png" }
```

| Type | Collision |
|---|---|
| `FLOOR` | solid |
| `WALL` | solid |
| `PLATFORM` | one-way platform, can jump up through it |
| `HAZARD` | hurts on contact |
| `LADDER` | climbable, no collision |
| `DECORATIVE` | none, art only |

### Tile properties

Any other key on a legend entry is kept as a property of that tile. The map system does not use it. The feature that needs it reads it back.

```json
"~": { "type": "HAZARD", "texture": "images/level1/river-styx-512px.png", "damage": "15" }
```

```java
TileDefinition tile = level.tileAt(x, y);
int damage = tile.getInt("damage", 10);  // 10 if missing or not a number
boolean secret = tile.flag("hidden");     // false if missing
```

| Property | Used by | Effect |
|---|---|---|
| `damage` | Hazard tiles | Health lost on contact. Defaults to 10 when not set. |

Use a property for new tile behaviour instead of adding a new `type`.

## Entity legend

```json
"entityLegend": {
  "P": { "type": "PLAYER" },
  "S": { "type": "ENEMY", "enemyType": "skeleton" },
  "R": { "type": "ENEMY", "enemyType": "ranged-skeleton" },
  "L": { "type": "LOOT" }
}
```

| Type | Extra keys | What spawns |
|---|---|---|
| `PLAYER` | none | The player. One per map. |
| `ENEMY` | `enemyType` | The enemy registered under that name. See [Enemy names](#enemy-names). |
| `LOOT` | none | A spot where loot is placed. The item itself is rolled from the loot table. |
| `MARKER` | `kind` (required), `id` and anything else | Nothing by itself. Marks a spot for other code to read. See [Markers](#markers). |

### Enemy names

These are the values `enemyType` accepts. Names ignore case. A name that is not listed here does not crash the level: that enemy is skipped and a warning is logged.

| Enemy | Names | Built by |
|---|---|---|
| Skeleton | `skeleton`, `enemy-skeleton-hoplite` | `NPCFactory.createSkeleton`. |
| Ranged skeleton | `ranged-skeleton`, `rangedskeleton` | `NPCFactory.createRangedSkeleton`. |
| Minotaur | `minotaur` | `NPCFactory.createMinotaur`. **Crashes when spawned:** `NPCs.json` has no `charge` block for it. |
| Centaur | `centaur`, `enemy-centaur` | `NPCFactory.createCentaur`. **Crashes when spawned:** `NPCs.json` has no `charge` block for it. |
| Cyclops | `cyclops` | `NPCFactory.createCyclops`. **Crashes when spawned:** its ranged cooldown in `NPCs.json` is shorter than its weapon's wind-up. |
| Ghost | `ghost` | `NPCFactory.createGhost`. Not for use in maps, does not fit the theme. |
| Ghost king | `ghostking`, `ghost_king` | `NPCFactory.createGhostKing`. Does not fit the theme. Used as Level 3's boss for now, until Minotaur or Cyclops is fixed. |
| Traveler (NPC) | `npc:traveler` | `NPCFactory.createTravelerNPC`. |

Use the first name listed for each. The others are kept so older maps still load.

### How a symbol becomes an enemy

The map never picks an entity's sprite. It only says what goes where:

1. The `entities` layer has an `S` at some tile.
2. `entityLegend` says `S` is an `ENEMY` named `skeleton`.
3. When the level loads, `LevelGameArea` asks `EntitySpawnRegistry` to build `skeleton`.
4. The registry calls the factory registered for that name, `NPCFactory.createSkeleton`.
5. The factory builds the enemy, including its sprite, animations, AI and health.

To change how an enemy looks or behaves, change its factory, not the map.

### Adding a new enemy

1. Write a factory method that takes the player entity and returns the new enemy, like the ones in `NPCFactory`.
2. Add one line to `DefaultEntitySpawns`:
   ```java
   EntitySpawnRegistry.registerIfAbsent("harpy", NPCFactory::createHarpy);
   ```
3. In a map, add a symbol for it and place that symbol in the `entities` layer:
   ```json
   "H": { "type": "ENEMY", "enemyType": "harpy" }
   ```

No map system code changes.

### Markers

A marker puts a named spot on the map for another system to use: an NPC, a pet, a checkpoint, a light. The map system reads it and hands it over. It does not spawn anything.

```json
"N": { "type": "MARKER", "kind": "npc", "id": "traveler" }
```

```java
for (Marker marker : level.markers("npc")) {
    // marker.id(), marker.position(), marker.get("anyKey")
}
```

`kind` groups markers and is required. `id` and any other keys are optional. Positions are in tiles, so multiply by `level.tileSize()` for world units. No map uses markers yet.

## Reading a level from code

Use `LevelView` rather than reading map data directly. It keeps working when the file format changes.

```java
LevelView level = levelGameArea.getLevel();

level.tileAt(x, y);         // the tile and its properties, or null
level.isSolid(x, y);
level.isSupporting(x, y);   // floors, walls and one-way platforms
level.isWalkable(x, y);
level.isHazard(x, y);
level.groundTiles();        // open tiles with solid footing
level.markers("npc");
```

Reading outside the map returns null or false instead of throwing.

## Checking a map

`ShippedMapsTest` loads every file in `assets/maps` on every push. The build fails if a map has no `terrain` layer, a spawn or doorway outside the map, a doorway to a map that does not exist, or a texture that is missing. Run it locally from `source/`:

```
./gradlew :core:test --tests "*ShippedMapsTest*"
```

## Symbols by level

Generated from the map files. If you change a map's legend, update its table here.

### Level 1: Out of the Underworld

File: `level1-greek.json`

**Entities**

| Symbol | Type | Spawns |
|---|---|---|
| `P` | `PLAYER` |  |
| `S` | `ENEMY` | `skeleton` |
| `R` | `ENEMY` | `ranged-skeleton` |
| `L` | `LOOT` |  |

**Tiles**

| Symbol | Type | Texture | Notes |
|---|---|---|---|
| `b` | `DECORATIVE` | `bg-catacomb-512px.png` |  |
| `v` | `DECORATIVE` | `bg-cavern-512px.png` |  |
| `u` | `DECORATIVE` | `bg-tunnel-512px.png` |  |
| `#` | `WALL` | `cavern-rock-512px.png` |  |
| `V` | `WALL` | `cavern-rock-veined-512px.png` |  |
| `^` | `WALL` | `cavern-ceiling-512px.png` |  |
| `_` | `FLOOR` | `cavern-floor-ash-512px.png` |  |
| `%` | `FLOOR` | `cavern-floor-sulfur-512px.png` |  |
| `-` | `PLATFORM` | `ledge-basalt-512px.png` |  |
| `=` | `PLATFORM` | `ledge-bone-512px.png` |  |
| `~` | `HAZARD` | `river-phlegethon-512px.png` |  |
| `S` | `HAZARD` | `river-styx-512px.png` | defined but not placed |
| `e` | `HAZARD` | `hazard-embers-512px.png` |  |
| `W` | `WALL` | `wall-limestone-512px.png` |  |
| `w` | `WALL` | `wall-limestone-cracked-512px.png` |  |
| `)` | `DECORATIVE` | `enemy-keres-512px.png` |  |
| `m` | `WALL` | `wall-limestone-mossy-512px.png` |  |
| `F` | `FLOOR` | `floor-limestone-512px.png` |  |
| `M` | `FLOOR` | `floor-marble-512px.png` |  |
| `P` | `PLATFORM` | `platform-marble-512px.png` |  |
| `p` | `PLATFORM` | `platform-wood-512px.png` |  |
| `D` | `DECORATIVE` | `frieze-meander-512px.png` |  |
| `X` | `HAZARD` | `hazard-spikes-bronze-512px.png` |  |
| `L` | `HAZARD` | `hazard-firepit-512px.png` |  |
| `O` | `HAZARD` | `hazard-pit-512px.png` | defined but not placed |
| `l` | `LADDER` | `ladder-wood-512px.png` |  |
| `r` | `LADDER` | `ladder-bronze-512px.png` |  |
| `i` | `DECORATIVE` | `lift-cable-512px.png` |  |
| `C` | `WALL` | `crust-seam-512px.png` |  |
| `T` | `WALL` | `tunnel-wall-512px.png` |  |
| `t` | `FLOOR` | `tunnel-floor-512px.png` |  |
| `s` | `PLATFORM` | `tunnel-step-512px.png` |  |
| `G` | `WALL` | `gate-bronze-512px.png` | defined but not placed |
| `@` | `DECORATIVE` | `hero-hoplite-512px.png` |  |
| `!` | `DECORATIVE` | `decor-stele-512px.png` |  |
| `J` | `DECORATIVE` | `hero-fallen-512px.png` |  |
| `Y` | `DECORATIVE` | `item-xiphos-512px.png` |  |
| `A` | `DECORATIVE` | `decor-oil-lamp-512px.png` |  |
| `Q` | `DECORATIVE` | `decor-amphora-512px.png` |  |
| `U` | `DECORATIVE` | `decor-urn-512px.png` |  |
| `K` | `DECORATIVE` | `hazard-swinging-blade-512px.png` |  |
| `E` | `DECORATIVE` | `enemy-skeleton-hoplite-512px.png` |  |
| `R` | `DECORATIVE` | `decor-column-doric-512px.png` |  |
| `B` | `DECORATIVE` | `decor-bone-pile-512px.png` |  |
| `o` | `DECORATIVE` | `item-obol-512px.png` |  |
| `c` | `DECORATIVE` | `item-chest-512px.png` |  |
| `d` | `DECORATIVE` | `item-phial-red-512px.png` |  |
| `q` | `DECORATIVE` | `decor-gorgoneion-512px.png` |  |
| `+` | `DECORATIVE` | `decor-tripod-512px.png` |  |
| `k` | `DECORATIVE` | `hazard-flame-jet-512px.png` |  |
| `:` | `DECORATIVE` | `decor-chain-bronze-512px.png` |  |
| `z` | `DECORATIVE` | `item-pouch-512px.png` |  |
| `N` | `DECORATIVE` | `decor-olive-vine-512px.png` |  |
| `a` | `DECORATIVE` | `item-phial-olive-512px.png` |  |
| `$` | `DECORATIVE` | `item-key-bronze-512px.png` |  |
| `&` | `DECORATIVE` | `item-bolt-512px.png` |  |
| `H` | `DECORATIVE` | `item-hoplon-512px.png` |  |
| `y` | `DECORATIVE` | `item-phial-blue-512px.png` |  |
| `?` | `DECORATIVE` | `decor-ember-vent-512px.png` |  |
| `h` | `DECORATIVE` | `decor-stalagmite-512px.png` |  |
| `j` | `DECORATIVE` | `decor-stalactite-512px.png` |  |
| `Z` | `DECORATIVE` | `enemy-shade-512px.png` |  |
| `;` | `DECORATIVE` | `decor-column-broken-512px.png` |  |
| `(` | `DECORATIVE` | `enemy-cerberus-512px.png` |  |
| `n` | `DECORATIVE` | `item-laurel-512px.png` |  |
| `g` | `DECORATIVE` | `gate-exit-512px.png` |  |
| `[` | `DECORATIVE` | `lift-car-512px.png` |  |
| `]` | `DECORATIVE` | `lift-winch-512px.png` |  |

### Level 2: Mount Olympus

File: `level2.json`

**Entities**

| Symbol | Type | Spawns |
|---|---|---|
| `P` | `PLAYER` |  |
| `S` | `ENEMY` | `skeleton` |
| `R` | `ENEMY` | `ranged-skeleton` |
| `L` | `LOOT` |  |

**Tiles**

| Symbol | Type | Texture | Notes |
|---|---|---|---|
| `O` | `WALL` | none | foothill-soil |
| `E` | `WALL` | none | foothill-grass-edge |
| `Q` | `WALL` | none | quarry-marble-cut |
| `R` | `WALL` | none | quarry-rubble |
| `g` | `WALL` | none | cliff-granite |
| `S` | `WALL` | none | summit-marble |
| `I` | `WALL` | none | summit-gold-inlay |
| `K` | `PLATFORM` | none | cliff-shelf |
| `c` | `PLATFORM` | none | cloud-solid |
| `d` | `PLATFORM` | none | cloud-drift; defined but not placed |
| `f` | `PLATFORM` | none | cloud-fade |
| `t` | `PLATFORM` | none | cloud-thermal |
| `m` | `PLATFORM` | none | cloud-storm |
| `P` | `DECORATIVE` | none | cliff-piton |
| `V` | `DECORATIVE` | none | summit-pillar-decoration |
| `X` | `HAZARD` | none | rockslide |

### Level 3: Zeus's Palace

File: `level3.json`

**Entities**

| Symbol | Type | Spawns |
|---|---|---|
| `P` | `PLAYER` |  |
| `Z` | `ENEMY` | `ghostking` |
| `L` | `LOOT` |  |

**Tiles**

| Symbol | Type | Texture | Notes |
|---|---|---|---|
| `#` | `WALL` | `summit-marble-512px.png` |  |
| `G` | `WALL` | `summit-gold-inlay-512px.png` |  |
| `F` | `WALL` | `floor-marble-512px.png` |  |
| `b` | `DECORATIVE` | `bg-sky-summit-512px.png` |  |
| `\|` | `DECORATIVE` | `decor-column-doric-512px.png` |  |
| `q` | `DECORATIVE` | `decor-gorgoneion-512px.png` |  |
| `t` | `DECORATIVE` | `decor-tripod-512px.png` |  |
| `o` | `DECORATIVE` | `decor-oil-lamp-512px.png` |  |
| `v` | `DECORATIVE` | `decor-shrine-votive-512px.png` |  |
| `^` | `DECORATIVE` | `cloud-storm-512px.png` |  |

