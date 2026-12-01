# Tic-Tac-Toe

A small browser-based Tic-Tac-Toe game where you play as X against a computer opponent. The game is implemented as a standalone HTML page with its styles and JavaScript included in `index.html`.

## Features

- Start screen and interactive 3 × 3 game board.
- Play as X against the computer as O.
- Computer selects an immediate winning move or blocks an immediate player win when available; otherwise it prefers the center, then a corner, then an open cell. It is a simple move heuristic, not a full game-tree search.
- Detects wins and draws, highlights the winning line, and tracks wins, losses, and draws during the current page session.
- New Game button resets the board while keeping the current session's scores.
- Responsive layout and accessible labels for the board and cells.

## Tech stack

- HTML
- CSS
- Vanilla JavaScript

There are no external libraries, package dependencies, build tools, or environment variables for the browser game.

## Project structure

```text
.
├── index.html             # Browser game, styles, and game logic
├── tic-tac-toe.png        # Page icon
├── favicon.png            # Additional icon asset
├── start-button.png       # Start screen button artwork
├── tic-tac-toe_game.apk   # Included Android package artifact
└── tic-tac-toe_game.tar.gz # Included source/archive artifact
```

The APK and tar archive are included downloads. The browser game described above runs from `index.html`; it does not require either artifact.

## Getting started

No installation or build step is needed. Clone or download the repository and open `index.html` in a modern web browser. Keep the PNG files alongside it so the page icon and start button artwork load correctly.

You can also serve the files locally with Python 3:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000> in your browser.

## Usage

1. Open the page and select the start button.
2. Choose an empty square to place X. The computer then places O.
3. Continue until a player wins or the board is full. The result and session score appear above the board.
4. Select **New Game** to play again.

## Possible future improvements

- Use a complete minimax strategy for computer moves.
- Add a choice of difficulty or a two-player mode.
- Save scores between browser sessions.

## Contributing

Suggestions and small improvements are welcome. Open an issue to discuss a change, or submit a pull request with a clear description of what you changed.
