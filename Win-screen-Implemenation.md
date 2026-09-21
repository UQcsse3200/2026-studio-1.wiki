# Win Screen

## Overview

The Win Screen feature provides a clear visual response when the player completes the game's win condition. When the Win Screen is triggered, the game displays a **YOU WIN!** popup and stops the main game world from continuing to update.

The feature also provides **Play Again** and **Main Menu** options, allowing the player to either restart the game or return to the main menu.

During development, the Win Screen can be triggered using the `win` terminal command for testing purposes. The final game win condition can be connected to the same Win Screen functionality once it has been determined by the group.

## Changes Made

### 1. Win Screen UI

The `WinScreenDisplay` class is responsible for creating and displaying the Win Screen user interface.

The popup contains:

* A **YOU WIN!** title.
* A **Play Again** button.
* A **Main Menu** button.

The popup is initially hidden and is displayed when the win condition is triggered.

The Win Screen is displayed using:

```java
public void showWinScreen() {
  rootTable.setVisible(true);
}
```

This makes the Win Screen visible over the game screen.

### 2. Win Screen Display

The Win Screen uses a dedicated UI component to separate the visual win-state interface from the underlying game logic.

The display contains the win message and the available player actions.

The general layout is:

```text
        YOU WIN!

      [ Play Again ]

      [ Main Menu ]
```

This provides clear feedback to the player that the game has been successfully completed.

### 3. Win Command

A `win` command was added to the terminal/debug system to allow the Win Screen to be tested before the final game win condition is implemented.

The command is:

```text
win
```

When the command is executed, the Win Screen is shown.

This provides a convenient way to test the Win Screen independently of the final game-specific win condition.

### 4. Game Pausing

When the Win Screen is displayed, the main game world is stopped from continuing to update.

This ensures that gameplay does not continue behind the Win Screen.

The game is prevented from continuing actions such as:

* Player movement.
* Entity updates.
* Physics updates.
* Health changes caused by ongoing gameplay.
* Other normal gameplay interactions.

This behaviour is consistent with the existing Death Screen and Pause Menu functionality.

### 5. Play Again Functionality

The **Play Again** button allows the player to restart the game after reaching the Win Screen.

The button is connected to the game's main game screen so that selecting **Play Again** returns the player to gameplay.

This allows the player to start another playthrough without having to close or restart the application.

### 6. Main Menu Functionality

The **Main Menu** button allows the player to return to the main menu after completing the game.

The button changes the current screen back to the main menu, allowing the player to navigate away from the completed game.

## Game Flow

The Win Screen functionality follows this sequence:

1. The player reaches the game's win condition.
2. The Win Screen is triggered.
3. `WinScreenDisplay` displays the **YOU WIN!** popup.
4. The normal game-world updates are stopped.
5. The player is presented with the available options.
6. The player selects an available option.
7. **Play Again** returns the player to the main game.
8. **Main Menu** returns the player to the main menu.

During development, the win sequence can be tested by entering the `win` command in the terminal.

## Win Screen Layout

The Win Screen is displayed as a popup over the game screen.

The interface contains:

```text
        YOU WIN!

      [ Play Again ]

      [ Main Menu ]
```

The popup provides immediate feedback that the player has completed the game and gives the player clear options for what to do next.

## Files Involved

The main files involved in the Win Screen implementation are:

* `WinScreenDisplay.java` – creates and manages the Win Screen popup and buttons.
* `WinCommand.java` – provides the terminal/debug command used to trigger the Win Screen.
* `MainGameScreen.java` – controls the main game screen and ensures the game world stops updating when the Win Screen is displayed.
* `MainGameActions.java` – provides game actions used by the main game.

## Testing

The Win Screen functionality was tested using the terminal/debug `win` command.

### Test 1: Win Screen Trigger

**Steps:**

1. Start the game.
2. Enter the main game.
3. Open the terminal/debug interface.
4. Enter the `win` command.
5. Observe the game screen.

**Expected Result:**

The Win Screen is triggered and the **YOU WIN!** popup is displayed.

**Result:**

Passed.

### Test 2: Win Screen Display

**Steps:**

1. Start the game.
2. Enter the main game.
3. Execute the `win` command.
4. Observe the game screen.

**Expected Result:**

A **YOU WIN!** popup appears over the game screen with **Play Again** and **Main Menu** buttons.

**Result:**

Passed.

### Test 3: Game Stops After Win

**Steps:**

1. Start the game.
2. Enter the main game.
3. Execute the `win` command.
4. Observe the game after the Win Screen appears.

**Expected Result:**

The normal game-world updates stop while the Win Screen is displayed.

**Result:**

Passed.

### Test 4: Play Again

**Steps:**

1. Start the game.
2. Enter the main game.
3. Execute the `win` command.
4. Click **Play Again**.

**Expected Result:**

The game returns to the main game screen and allows the player to start playing again.

**Result:**

Passed.

### Test 5: Main Menu

**Steps:**

1. Start the game.
2. Enter the main game.
3. Execute the `win` command.
4. Click **Main Menu**.

**Expected Result:**

The game returns to the main menu.

**Result:**

Passed.

## Dependencies

No additional external dependencies were required for the Win Screen implementation.

The implementation uses existing game systems and components, including:

* Existing screen management.
* Existing entity and service systems.
* Existing UI components.
* Existing game action mechanisms.
* Existing terminal/debug command system.
* Existing pause/game update mechanisms.

## Integration With Existing Systems

The Win Screen integrates with the existing game screen and UI architecture.

The Win Screen is implemented as a separate display component rather than modifying the underlying gameplay
