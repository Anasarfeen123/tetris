<div align="center">

# Tetris

A fullscreen Tetris built from scratch in Python with Pygame, with a ghost piece, hard drop, music and sound effects.

[![Play the browser version](https://img.shields.io/badge/Play%20the%20browser%20version-a84b00?style=for-the-badge)](https://anasarfeen123.github.io/arcade/)

<img src="docs/screenshot.png" width="320" alt="A Tetris game in progress, with an outlined ghost piece showing where the falling block will land">

</div>

## Run it

You need Python 3.10 or newer.

```bash
git clone https://github.com/Anasarfeen123/tetris.git
cd tetris
pip install pygame
python main.py
```

The window is fixed at 1920×1025, so it looks best on a 1080p screen or larger.

## Controls

| Key | Action |
|---|---|
| <kbd>←</kbd> <kbd>→</kbd> | Move |
| <kbd>↑</kbd> | Rotate |
| <kbd>↓</kbd> (hold) | Fall faster |
| <kbd>V</kbd> | Drop straight to the bottom |
| <kbd>Space</kbd> | Pause or resume |
| <kbd>E</kbd> | Show or hide the ghost piece |
| <kbd>R</kbd> | Restart |
| <kbd>Q</kbd> or <kbd>Esc</kbd> | Quit |

## Scoring

You get 1 point for each block that lands and 10 for each line you clear.

## How it's organised

| File | What it does |
|---|---|
| `main.py` | Game loop, keyboard input, sound and on-screen text |
| `blocks.py` | The shapes, plus movement, rotation, landing and the ghost piece |
| `grid.py` | The 10×25 board, locked cells and line clearing |
| `algo.py` | An unfinished start on a bot that plays by itself (not used yet) |

## Credits

Music by [Krzysztof Szymanski](https://pixabay.com/users/djartmusic-46653586/) and sound effects by [floraphonic](https://pixabay.com/users/floraphonic-38928062/), both from Pixabay.
