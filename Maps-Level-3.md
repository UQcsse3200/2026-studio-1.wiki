## Level 3: Zeus's Palace

Level 3 is the final area of the game: a storm-battered palace suspended above the clouds, culminating in a confrontation with Zeus.

Unlike the exploration-heavy previous levels, Zeus's Palace is designed as a focused boss arena with symmetrical architecture, elevated platforms, lightning hazards and a single major enemy encounter.

### Arena Structure

| Area | Purpose |
|--------|--------|
| Grand Hall | Main combat floor where the player enters |
| Side Platforms | Elevated combat positions accessed via ladders |
| Upper Dais | Zeus's throne platform and final battle area |
| Storm Sky | Animated backdrop visible beyond the palace walls |

The palace is highly symmetrical, encouraging movement between the floor, ladders and elevated platforms during the boss encounter.

### Environment

| Feature | Description |
|----------|----------|
| Marble halls | Main arena flooring |
| Gold-inlaid dais | Central throne platform |
| Colonnades | Decorative palace supports |
| Banners and statues | Olympus-themed palace decoration |
| Throne of Zeus | Elevated focal point of the arena |
| Storm clouds | Animated background beyond the palace |

### Tile Set

| Symbol | Tile | Type | Notes |
|----------|----------|----------|----------|
| `#` `%` `&` | Palace walls | WALL | Multiple marble wall variants |
| `h` `i` | Hall flooring | FLOOR | Main combat floor |
| `c` `d` | Colonnade flooring | FLOOR | Side sections |
| `t` | Dais floor | FLOOR | Throne platform |
| `g` | Gold inlay | FLOOR | Decorative central flooring |
| `<` `-` `>` | Floating platforms | PLATFORM | Elevated combat areas |
| `H` | Ladder | LADDER | Access to upper platforms |
| `!` | Charged floor | HAZARD | Lightning-infused damage tile |

### Hazards

| Hazard | Description |
|----------|----------|
| Charged floor (`!`) | Electrified terrain powered by Zeus's divine lightning |

Charged floor tiles emit blue-white lighting and punish players who remain stationary during the fight.

### Enemies

| Entity | Role |
|----------|----------|
| Zeus | Final boss encounter |

Zeus is the only mandatory enemy in the level and serves as the final challenge of the game.

### Loot

Several loot spawns are scattered throughout the palace:

| Location |
|-----------|
| Throne approach |
| Side colonnades |
| Elevated platforms |
| Upper hall sections |

These provide the player with a final opportunity to prepare before engaging Zeus.

### Lighting

| Setting | Value |
|----------|----------|
| Ambient colour | `elysian_fade` |
| Ambient intensity | `0.15` |
| Player light radius | `3.5` |

The palace is intentionally darker than earlier areas, with most illumination provided by braziers, lightning effects and environmental glow sources.

### Atmospheric Effects

The backdrop consists of multiple parallax layers:

1. Night storm sky
2. Distant lightning flashes
3. Cloud sea and mountain peaks
4. Colossal statues
5. Palace colonnades
6. Drifting mist
7. Great hall arches

A weather overlay continuously renders rain, sparks and wind effects across the arena.

### Boss Arena Layout

```
        Zeus's Throne
              ▲
      ┌────────────────┐
      │ Upper Dais     │
      └────────────────┘
           ▲      ▲
       Platforms Platforms
           │      │
        Ladders Ladders
           │      │
══════════════════════════
      Grand Hall
══════════════════════════
      Player Spawn
```

### Intended Progression

1. Enter Zeus's Palace.
2. Gather any remaining loot scattered throughout the arena.
3. Climb through the palace platforms and ladder routes.
4. Reach the throne platform.
5. Engage Zeus.
6. Avoid charged lightning tiles while navigating the arena.
7. Defeat Zeus.
8. Complete the game.

Zeus's Palace is intentionally compact compared to earlier levels, shifting the focus away from exploration and entirely onto the final boss battle.