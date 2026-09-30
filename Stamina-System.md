# Stamina System

## Overview

The Stamina System allows the player to manage a limited stamina resource while using movement abilities. Stamina is consumed when the player jumps, dashes, slides and attacks and then regenerates over time after stamina has been used.

The stamina value is displayed through the game's UI so that the player can monitor their remaining stamina.

## Features

- Stamina has a maximum value of **100**.
- Jumping consumes **10 stamina**.
- Dashing consumes **20 stamina**. 
- Attacking consumes **5 stamina**.
- Sliding consumes **15 stamina**.
- Stamina cannot decrease below **0**.
- The player cannot perform a stamina-consuming movement action when they do not have enough stamina.
- Stamina regeneration is delayed after stamina is consumed.
- Stamina regenerates at a rate of **5 stamina per second** after the regeneration delay.
- Stamina cannot regenerate above the maximum value of **100**.
- The current stamina value is sent to the UI to update the stamina bar.

## Implementation

### StaminaComponent

The `StaminaComponent` manages the player's stamina value and provides methods for:

- Getting the current stamina.
- Getting the maximum stamina.
- Checking whether the player has enough stamina for an action.
- Consuming stamina.
- Regenerating stamina.
- Accessing the stamina costs for jumping and dashing.
- Accessing the stamina regeneration rate.

The stamina system uses the following values:

| Property | Value |
|---|---:|
| Maximum Stamina | 100 |
| Jump Cost | 10 |
| Dash Cost | 20 |
| Slide Cost | 15 |
| Attack Cost | 5 |
| Regeneration Rate | 5 per second |
| Regeneration Delay | 3 seconds |

When stamina is consumed, the value is clamped to zero to prevent negative stamina values.

A **3-second regeneration delay** is applied whenever stamina is consumed. Once the delay has elapsed, stamina regenerates at 5 stamina per second until the maximum value of 100 is reached.

### Jump Integration

The `PlatformerComponent` checks whether the player has enough stamina before allowing a jump.

If sufficient stamina is available:

1. The jump is performed.
2. The appropriate amount of stamina is consumed.
3. The jump state is updated.

If there is insufficient stamina, the jump is not performed.

This check also applies to wall jumps and double jumps.


### Dash Integration

The dash system checks the player's available stamina before performing a dash.

A successful dash consumes **20 stamina**. If the player has less than the required stamina, the dash cannot be performed.


### Attack Integration

The attack system checks the player's available stamina before performing an attack.

A successful attack consumes 5 stamina. If the player does not have at least 5 stamina, the attack is not performed.

The stamina check occurs before the existing attack functionality, including melee damage, weapon attacks, and the attack cooldown.

The existing attack cooldown remains unchanged.


### Slide Integration

The slide system checks the player's available stamina when the slide begins.

A successful slide consumes 15 stamina. If the player does not have enough stamina, the slide is not performed.

Stamina is consumed once when the slide starts rather than continuously throughout the slide. The existing slide duration and movement behaviour remain unchanged.

The slide is triggered by the player's L-Shift input.


### UI Integration

The current stamina value is sent through the entity event system using the `updateStamina` event.

The stamina display uses this value to update the stamina bar shown to the player.

## UML Diagram

<img width="683" height="373" alt="image" src="https://github.com/user-attachments/assets/e2e7ebab-dfed-4898-8867-c97bb2e9fe2b" />

## Sequence Diagram 


## Testing

Unit tests have been implemented for the `StaminaComponent`.

The tests cover:

- Initial stamina value.
- Maximum stamina value.
- Checking sufficient stamina.
- Stamina consumption.
- Preventing stamina from going below zero.
- Jump stamina cost.
- Dash stamina cost.
- Stamina regeneration.
- Preventing regeneration from exceeding the maximum stamina.
- Stamina regeneration rate.

The regeneration test accounts for the regeneration delay before stamina begins recovering.

## Current Behaviour
-The current stamina flow is:

-The player starts with 100 stamina.

-Jumping consumes 10 stamina.

-Dashing consumes 20 stamina.

-Attacking consumes 5 stamina.

-Sliding using L-Shift consumes 15 stamina.

-Stamina cannot fall below 0.

-After stamina is consumed, regeneration is delayed for 3 seconds.

-After the delay, stamina regenerates at 5 stamina per second.

-Regeneration stops when stamina reaches 100.

-Jumping, dashing, attacking, and sliding are prevented when the player does not have enough stamina for the respective action.
The stamina UI is updated whenever the stamina value changes.

## Future Improvements

-Further balance stamina costs and regeneration values based on gameplay testing.

-Improve visual feedback when the player does not have enough stamina to perform an action.

-Improve the visual feedback associated with stamina regeneration and depletion.

-Add additional stamina-related gameplay mechanics if required by future game features.