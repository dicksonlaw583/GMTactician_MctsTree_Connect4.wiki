# Setup

`rm_init` initializes several important system-wide properties in its Room Creation Code:

- Calling `randomize()` (important since MCTS is dependent on it)
- Self-test the main `Connect4State` class
- Setting up 15-20 instances of the background animation helper `obj_background_symbol` (which will persist throughout the game as decor and also as proof that the MCTS daemon is non-blocking)
- Reading the saved MCTS playout count `global.mctsPlayouts` from the previous session
- Initializing the `global.playerIsAi` and `global.playerName` arrays, which describe the identity of the yellow (0) and red (1) players

# UI

`System/UI` contains several objects that appear as GUI elements in the main menu.

- `obj_quitter`: Handles backspace/escape keystrokes via its overridable `onQuit()` method.
- `obj_slider`: A slider UI element. Has overridable `onUpdate(v)` and `onRelease(v)` methods for listening to input. The instance in `rm_menu` overrides it to edit and save `global.mctsPlayouts`.
- `obj_text`: A simple text element. Text overridden using the Object Variables interface.
- `obj_text_button`: A simple text button. Text overridden using the Object Variables interface, and has an overridable `onClick()` method for triggering actions on click. The instances in `rm_menu` have these values overridden to go to `rm_game` with specified matchup settings or quit the game.