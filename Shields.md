# Shields

## Overview

The shield system was introduced in Sprint 2 to allow the player to block incoming damage.

The shield is implemented as an entity component and works with the existing player combat and health systems.

## Shield Behaviour

When the shield is activated:
- incoming damage can be blocked
- the shield remains active for its configured duration
- the shield expires automatically
- damage returns to normal once the shield is no longer active

## Integration

The shield system is connected to the player's combat and health components.

It is designed to work alongside other defensive effects, including the Resistance potion, without replacing the existing combat system.

## Testing

The shield functionality was tested for:
- shield activation
- blocking incoming damage
- shield duration
- shield expiry
- behaviour when no shield is active