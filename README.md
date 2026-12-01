# Tic-Tac-Toe

A Tic-Tac-Toe game that began as a Python and Pygame desktop project and was later converted into a browser game using HTML, CSS, and JavaScript. Both versions let you play as X against the computer as O.

## Original version: Python and Pygame

The original game is written in Python with Pygame. Its source files and game artwork are included in [`tic-tac-toe_game.tar.gz`](tic-tac-toe_game.tar.gz), under the `assets/` directory.

To run it, install Python 3 and Pygame, extract the archive, and run `main.py` from the extracted `assets` directory:

```bash
python -m pip install pygame
tar -xzf tic-tac-toe_game.tar.gz
cd assets
python main.py
```

## Converted version: Browser game

The converted version is the standalone [`index.html`](index.html) page. It includes its CSS and JavaScript, so it does not need a build step, package installation, or server. Open `index.html` in a modern browser to play. Keep the PNG files in the project folder so the page icon and start screen artwork can load.

You can also serve the project locally with Python 3:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Gameplay

- Select the start button, then choose an empty square to place X. The computer responds as O.
- The computer takes an immediate winning move or blocks an immediate player win when possible. Otherwise, it prefers the center, then a corner, then another open square. This is a simple heuristic rather than a full game-tree search.
- Wins and draws are detected, the winning line is highlighted, and the browser version tracks wins, losses, and draws during the current page session.
- Select **New Game** to reset the board while keeping the current browser session's score.

## Project files

```text
.
├── index.html              # Converted browser game, styles, and game logic
├── tic-tac-toe.png         # Browser page icon
├── favicon.png             # Additional icon asset
├── start-button.png        # Browser start screen artwork
├── tic-tac-toe_game.tar.gz # Original Python/Pygame source and assets
└── tic-tac-toe_game.apk    # Android package artifact
```

The archive also contains the Pygame source (`main.py` and `functions.py`) and artwork. The APK is included as a download; the browser version does not require it.
