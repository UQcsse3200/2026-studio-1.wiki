# Overview
There are various status effects that can be applied to the player such as speed or health effects. This can take effect from attacks from enemies (such as a poison arrow) or from items being equipped or used (such as a regeneration potion).

# Health Effects
```java
public HealthEffectComponent(int time, int healthChange) {}
```
Health effects are used to make a numerical change to the entity's current health. This can be done over time by providing an integer to the time argument. This will be the number of updates the effect will take to apply the full amount of health change specified in the healthChange argument. Providing a positive `healthChange` value will increase the entity's health, while a negative value will decrease its health. Giving a `time` of 0 will apply the `healthChange` value instantly.

## For example,
```java
new HealthEffectComponent(5, 50)
```
(providing `time = 5` and `healthChange = 50`) will increase the entity's health by 50 points over 5 update cycles: 10 hp per update for 5 updates.

## Usages
This can be used for:
- Regeneration potions (`time > 0`, positive `healthChange`)
- Instant health potions or food (`time = 0`, positive `healthChange`)
- Poison potions or attacks (`time > 0`, negative `healthChange`)

# Speed Effects
```java
public SpeedEffectComponent(int time, float speedMultiplier) {}
```
Speed effects apply a multiplier to the entity's current speed for the given amount of `time` (in number of updates). Providing a `speedMultiplier` of `0` will freeze the entity. A `speedMultiplier > 1` will increase the entity's speed (speeding up). A `speedMultiplier < 1` will decrease the entity's speed (slowing down).  Giving a `time` value of 0 will apply the `healthChange` value instantly.

## For example,
```java
new SpeedEffectComponent(5, 0.5)
```
(providing `time = 5` and `speedMultiplier = 0.5`) will halve (slow down) the entity's speed for 5 update cycles.

## Usages
This can be used for:
- Slowing attacks (`0 < speedMultiplier < 1`)
- Freezing attacks (`speedMultiplier = 0`)
- Regeneration potions (`time > 0`, positive `healthChange`)
- Instant health potions or food (`time = 0`, positive `healthChange`)
- Poison potions or attacks (`time > 0`, negative `healthChange`)