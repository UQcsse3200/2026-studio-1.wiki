 ```
 private void slide(boolean pressed) {
    if (pressed) {
      sliding = true;
      SlideTimer = 0;
      textureRenderComponent.setTexture(SLIDE_TEXTURE);
      slidingAction(walkDirection.cpy());

    } else {
      sliding = false;
      textureRenderComponent.setTexture(NORMAL_TEXTURE);
    }
  }
```
It is used for slide feature for player. Pressed is used to make sure the key for slide (left shift) is pressed. Each time the key is pressed, the timer will be reset to 0. textureRenderComponent.setTexture is used to change the body of player.

  private void slidingAction(Vector2 direction) {
    Body body = physicsComponent.getBody();
    Vector2 impulse = direction.cpy().scl(slidespeed);
    body.applyLinearImpulse(impulse, body.getWorldCenter(), true);
  }

impulse is used to 