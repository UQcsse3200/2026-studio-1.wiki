# PlatformerComponent

## Purpose
This component provides a jump ability to the player (and hopefully other entities down the line) that the component is attached to. It has double jump and super jump capabilities that can be opted into by the Setter functions or through the constructor. This paves the way for powerups later on which may include a double or super jump.

## Calculating the jump
To jump, it takes in a Vector2 from the listener and determines if the entity is grounded unless the double jump ability is turned on and there's double jumps left, if neither is true then the player won't jump. The base jump scaler (and super jump scaler if the super jump ability was turned on) is applied. The jumping field is then turned on.
```
public boolean isGrounded() {
    Body body = physicsComponent.getBody();
    return (body.getLinearVelocity().y == 0);
  }
```

```
private void jump(Vector2 direction) {
    if (isGrounded() || (doubleJumpPowerup && doubleJumpRemaining > 0)) {
      this.jumpDirection.y = direction.y;
      this.jumpDirection.y *= baseJumpScaler;
      if (!isGrounded()) doubleJumpRemaining--;
      if (superJumpPowerup) this.jumpDirection.y *= superJumpScaler;
      jumping = true;
    }
    if (doubleJumpPowerup && isGrounded()) {
      doubleJumpRemaining = maxDoubleJump;
    }
  }
```

## Applying the jump
The jump has a scaler (MAX_SPEED) applied to it which is passed to the function by the entity. The mass of the object is applied to the jump and the jump is then applied to the entity as a linear impulse.
```
public void updateJump(Vector2 MAX_SPEED) {
    if (jumping) {
      Body body = physicsComponent.getBody();
      Vector2 desiredVelocity = jumpDirection.cpy().scl(MAX_SPEED);
      Vector2 jumpImpulse = desiredVelocity.scl(body.getMass());
      body.applyLinearImpulse(jumpImpulse, body.getWorldCenter(), true);
      jumpDirection.y = 0;
      jumping = false;
    }
  }
```