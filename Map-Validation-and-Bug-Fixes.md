# Map Validation and Bug Fixes

## Overview

The map validation system detects structural and gameplay issues before they reach manual playtesting. It validates all shipped maps, including Level 1, Level 2, Level 3, and secret rooms.

## Validation Checks

The validator checks for:

- Missing collision layers.
- Open map boundaries.
- Player, enemy, NPC, and loot spawns outside the map.
- Unsupported or obstructed spawn positions.
- Doorway footprints outside the map or overlapping solid terrain.
- Missing doorway destinations.
- Unsafe destination spawn positions.
- Arrival positions that overlap another transition and cause an immediate loop.
- Missing textures and invalid backdrop or sub-level references.

## Map Fixes

Issue #389 addressed several map problems:

- Reduced obstruction from the Level 2 Base–Skies transition title.
- Fixed the blocked Hounds’ Den doorway.
- Moved unsupported NPC and loot placements onto valid terrain.
- Moved enemies away from secret-room return points.
- Ensured doorway destinations provide safe footing.
- Prevented immediate doorway transition loops.

## Automated Testing

Regression tests cover:

- Every shipped map.
- Secret-room entrances and exits.
- Safe return locations.
- Enemy distance from room-return positions.
- Doorway footprints and destination positions.
- NPC and loot footing.
- Bottom-row and out-of-bounds spawns.

Relevant tests:

- `MapValidatorTest.java`
- `ShippedMapsTest.java`
- `SideRoomsTest.java`
- `SubLevelTitleDisplayTest.java`

## Related Work

- [Issue #389: Find and fix map bugs](https://github.com/UQcsse3200/2026-studio-1/issues/389)
- [PR #501: Fix map transitions and spawn validation](https://github.com/UQcsse3200/2026-studio-1/pull/501)