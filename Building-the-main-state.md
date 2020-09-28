# Data-Oriented Game Development

With action-oriented games, most GM users will likely be used to the model where object instances drive the main logic of a game. However, Connect 4 is not an example of one. Its focus is on the *abstract data* that underlies the visual presentation --- it is a *data-oriented* game. **As a result, the project begins by developing the self-contained, purely abstract game state class.** Only after this is complete do input detectors, controllers and "dumb" visual elements (i.e. containing no game logic) get introduced.

# The Accessory Types

Recall from [the documentation for GMTactician: MCTS Devkit](https://github.com/dicksonlaw583/GMTactician_MctsTree/wiki/Defining-Your-Game) that the main state should implement 5 types to describe the game. The first 4 types are as follows:

## `Move`
With 7 columns to choose from, a move will be denoted by a single integer from 0 through 6.

## `Player`
Yellow will be denoted as 0 and red as 1. Then the opponent of `p` will be denoted `1-p`.

## `Memo`
With 7x6=42 cells on the board and 1 last cell for the current player, a memo will take the form of a 43-entry array.

## `PlayoutResult`
The playout result will be `undefined` when the game isn't over yet. If it is over, it will take the form of a 5-entry array, with index 0 indicating the score of the game (0=yellow win, 0.5=tie, 1=red win), and the indices 1-4 indicating where the 4 winning pieces are. The MCTS tree will use only index 0, while the gameplay controller will use all 5 indices to produce an appropriate win screen.

# The Main State (`Connect4State` in `Connect4_classes`)

The main state has a `board` field for the current board layout, and a `player` field for the current player.

While a naive implementation would naturally use a 2D array for `board`, it is much more efficient instead to use a 1D array in row-major order. For a standard 7x6 Connect-4 board, the 1D array index representing each square is shown below:

| 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| 21 | 22 | 23 | 24 | 25 | 26 | 27 |
| 28 | 29 | 30 | 31 | 32 | 33 | 34 |
| 35 | 36 | 37 | 38 | 39 | 40 | 41 |

## Test-Driven Development

Each of the [9 required methods for randomness-free games](https://github.com/dicksonlaw583/GMTactician_MctsTree/wiki/Defining-Your-Game#state) was developed with a corresponding test in `connect4_test_all`. This helps reduce the incidence of errors and omissions, which often cascade out of control if called hundreds or thousands of times by the MCTS engine. The testing framework is provided by [GMAssert 2](https://github.com/dicksonlaw583/gmassert2/).

This table shows the 9 required methods and their corresponding test scripts, in the order that I chose the implement them:

| Method | Test | Comment |
| --- | --- | --- |
| `readMemo` | `connect4_test_read_memo` | Easy to do due to 1D row-major format. |
| `getMemo` | `connect4_test_get_memo` | Natural follow-up to `readMemo`. |
| `clone` | `connect4_test_clone` | Natural follow-up to memo methods. |
| `getCurrentPlayer` | `connect4_test_get_player` | Very easy for full-information, randomness-free games. |
| `getMoves` | `connect4_get_moves` | Very important to do early. Fortunately quite easy to do in this case due to 1D row-major format, just check which column's top square is empty. |
| `isLegal` | `connect4_test_is_legal` | Natural follow-up to `getMoves`. |
| `applyMove` | `connect4_test_apply_move` | Usually the most complicated of all the methods, but tend to be quite trivial in placement games, which Connect-4 is. **Very important to test thoroughly, especially edge cases.** For this specific project, this method returns the position at which the placed piece landed, which the MCTS tree doesn't use but the gameplay controller does to place a visual representation of the piece. |
| `getPlayoutResult` | `connect4_test_final_get_playout_result` | Usually the second most complicated, but here is the most complex due to the number of cases to check (6 broad classes: rows, columns, NW-SE diagonal, NE-SW diagonal, draw, mid-game). **Also very important to test thoroughly, especially edge cases.** |
| `isFinal` | `connect4_test_final_get_playout_result` | Quick piggyback off `getPlayoutResult`. |

# The Inherited MCTS Tree (`Connect4MctsTree` in `Connect4Tree_classes`)

The only method needing manual implementation is `interpret(playoutResult, player)`, because `PlayoutResult` is not just a simple 0-1 figure.

A mid-way game (which `getPlayoutResult` returns `undefined` for) is treated as 0.5, as is a drawn game.

A won/lost game is scored similar to the stock `interpret(playoutResult, player)`, except the score value is extracted from index 0 of the playout result. The desired interpretation result is this:

| `player`\\`playoutResult[0]` | 0 | 0.5 | 1 |
| --- | --- | --- | --- |
| 0 | 1 | 0.5 | 0 |
| 1 | 0 | 0.5 | 1 |

Which `lerp(1-playoutResult[0], playoutResult[0], player)` satisfies.