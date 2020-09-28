# Dumb Agents

The board's visual presentation is provided by these objects, **none of which have direct access to the central state `global.state`**:

- `obj_board_manager`: Manages pieces placed onto the board.
- `obj_piece`: A single piece.
- `obj_player_manager`: Draws information for each player.

With action-oriented games, most GM users will likely be used to the model where all object instances have direct access to the game state, and often depend on each other. However, in data-oriented games where the underlying state is its own class, object instances responsible for visuals can be completely decoupled from the state, providing only helper methods for performing specific actions. With no dependence on an actual state, this makes their animation behaviours easy to develop and test independently.

# Flowchart

A single instance of `fce_00_init` (`fce` stands for "flow chart element") in `rm_game` controls all the other dumb agents in the room. It will change into the various `fce_*` objects during gameplay, each of which controls a specific step of play like a state in a finite state machine.

| Number | Label | Description |
| --- | --- | --- |
| `00` | `init` | Initialize the global game state to an empty board and a random starting player. Then give the turn to user input (`01a`) or the AI (`01b`), depending on what `global.playerIsAi` says is the current player. |
| `01a` | `player_move` | Set the player to say "Your Move" and wait for a click on the board. If the click is over a column that can be played in, it makes the move on the board and the central state, and proceeds to `02`. |
| `01b` | `ai_move` | Start a MCTS tree and an asynchronous evaluation daemon, then set the player to say "Thinking" and track the daemon. When the daemon finishes, it makes the move on the board and the central state, and proceeds to `02`. |
| `02` | `check_win` | Give the played piece some time to finish dropping, then check whether the game is finished. If finished, set the players to display their outcome (WIN/LOSE/DRAW), play a sound, highlight the winning pieces if any, and proceed to `03`. Otherwise, give the turn to user input (`01a`) or the AI (`01b`), depending on what `global.playerIsAi` says is the current player. |
| `03` | `game_over` | Wait for a click on the board, which would cause all the pieces to drop down. After a short delay allowing the pieces to fall out of sight, return to `00` to restart the game. |

I decided against the more popular single-object `switch` model of state machines because I wanted each state to have its own space and a fresh set of events. Notice for example that `fce_02_check_win` and `fce_03_game_over` both use the Alarm 0 event. Had I used the single-object `switch` approach, I would have had to use a different alarm for each (which I would run out of in more complex games) and also take care for their transition-in code (Create event) to cross-interact. In a turn-based context, the multi-object approach is much more manageable for driving the game flow.