## Overview

The shield system is introduced as a part of Sprint 2 to allow the player to block incoming damage, and is implemented as a loot and works with the existing player combat and health systems.

## Shield Behaviour

When the shield is activated using B key:
- incoming damage can be blocked
- the shield remains active for 30 seconds
- the shield expires automatically
- damage returns to normal once the shield is no longer active

## Integration

The shield system is connected to the player's combat and health components.

It is designed to work alongside other effects, without replacing the existing combat system.

## Testing

The shield functionality was tested for:
- shield activation
- blocking incoming damage
- shield duration
- shield expiry
- behaviour when no shield is active
