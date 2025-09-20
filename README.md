# Snake Game

A small, classic Snake game implemented in Java using Swing. This project is a self-contained learning/demo app that shows simple game logic (movement, apple spawning, collision detection) and basic UI with Swing.

## Features

- Classic Snake gameplay
- Keyboard controls using the arrow keys
- Apple spawning and score tracking
- Game over screen with a "New Game" button

## Project structure

- `GameController.java` — Game logic: snake movement, apple spawning, collision detection, and keyboard handling.
- `GamePanel.java` — Rendering and UI: draws the snake, apple, score, game over screen, and the "New Game" button.
- `SnakeGame.java` — Main entry point: creates the `GameController` and starts the game.

## Requirements

- Java JDK 8 or newer installed and available on your `PATH`.

## Build and run (Windows / cmd.exe)

1. Open a Command Prompt in the project root (where `SnakeGame.java` is located).

2. Compile the sources:

```bat
javac *.java
```

3. Run the game:

```bat
java SnakeGame
```

Notes:
- The project uses only standard Java and Swing; no external dependencies are required.

## Controls

- Arrow keys: Move the snake (`Up`, `Down`, `Left`, `Right`).

## Gameplay details

- The snake starts moving to the right with 6 body parts.
- Eating an apple increases the snake's length and increments the score.
- Colliding with the borders or with the snake's own body ends the game.
- After game over, a "New Game" button appears; clicking it restarts the game.

## Known issues & notes

- The apple placement check in `GameController.noOverlap()` is simplistic and contains a logic problem (it compares x and y coordinates across different indices). It may fail to detect overlap reliably in some cases.
- Border collision checks use `>` against `SCREEN_WIDTH`/`SCREEN_HEIGHT`. Depending on `UNIT_SIZE` and screen values this could lead to off-by-one or out-of-bound behavior.
- `GamePanel` creates the `JFrame` in the constructor and calls `frame.pack()`; the order and layout code could be cleaned up to avoid layout surprises.

## Suggested improvements

- Fix `noOverlap()` to correctly check whether any single snake segment matches both `appleX` and `appleY`.
- Add pause/resume functionality and a configurable difficulty (speed).
- Move window creation/packing outside `GamePanel` and use layout managers instead of absolute positioning for buttons.
- Add persistent high scores, sound effects, or a settings/options screen.

## License

This project is provided as-is for learning and demonstration purposes. No license file is included — add a `LICENSE` if you want to specify terms.

Enjoy!