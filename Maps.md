The Map System provides the spatial foundation for levels: a grid of typed tiles loaded from structured JSON files, the collision derived from that tile data, and the shared components other systems use to read map and spawn information.

## Pages

### Formatting
- **[Map Format](Map-Format)** | Guide for the "*New*" Map Formatting System

### Levels
- **[Level 1: Out of the Underworld](Maps-Level-1)** | the limestone Dungeon and the volcanic Nether: sub-levels, tile set, the central lift, challenge rooms, and the intended route.
- **[Level 2: Climb Mount Olympus](Maps-Level-2)** | the ascent from the foothills to the palace: bands, tile set, actors, and the intended route.
- **[Level 3: Zeus's Palace](Maps-Level-3)** | the storm-lit throne room boss arena: layout, tile set, charged-floor hazards, the Zeus fight, and winning the game.

### Tile-Based Level Map
- **[Tile-Based Level Map](Tile-Based-Level-Map)** | overview: the format, tile types, and layers.
- **[Tile-Based Level Map: Technical Reference](Tile-Based-Level-Map-Reference)** | classes, API, file format, and diagrams.

### Reusable Map Components
- **[Reusable Map Components](Reusable-Map-Components)** | shared `TileType`/`CollisionType`, the `MapLoader` interface, and spawn-point data structures.

### Collision Layer
- **[Collision Layer](Collision-Layer)** | turning tile data into Box2D colliders, and hazard-tile damage.
- **[One-Way Cloud Platforms](https://github.com/UQcsse3200/2026-studio-1/wiki/One%E2%80%90Way-Cloud-Platforms)** | Level 2 platforms that can be crossed from below and landed on from above.

### Integration
- **[Maps Migration Guide](Maps-Migration-Guide)** | what changed when the game moved from `ForestGameArea` to `LevelGameArea`, and how it affects other teams.
- **[Progression Mini-Map](Progression-Mini-Map)** | Vertical HUD indicator showing player progress across Levels.

### Debugging and Testing
- [Map Debugging Commands](Map-Debugging-Commands) | Commands for inspecting maps and testing gameplay.

## Contributing a page

Adding a map-related page? Create your wiki page, then add a bullet to the matching section above so it's discoverable. Keep page names in `Title-Case-With-Hyphens` so the links resolve.