# Functionality and Navigation

Part of the [Pause Menu](Pause-Menu) feature (issue #11). Covers input handling, menu navigation, and action logic - not visual layout (see Menu UI).

## Input
- Up/Down : move selection
- Confirm (Enter/Space, or mouse click): trigger selected option
- Esc: open/close pause menu

## Selection
- Tracked as an index into the menu options list
- Wraps around at the top/bottom
- Rendering of the highlight is handled by Menu UI, not here

## Actions
- **Resume:** unpause, unfreeze player/enemies, close menu
- **Restart:** reload current level
- **Quit:** transition to main menu

## Dependencies
- Pause Menu UI (for selection to attach to)

## Edge Cases
- Debounce navigation input to avoid skipping options
- Reset to default selection when menu reopens

## Related
- Task ticket: #35