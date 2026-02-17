# Hop!

A top-down 2D endless game: guide a duck across moving obstacles by timing your hops. One hop per tap.Don’t get hit!

## How to play

- **Goal:** Move up the screen by hopping one row at a time. Avoid the obstacles moving across each road row.
- **Score:** Your score is the number of rows you’ve reached (your highest row). Try to beat your best.
- **Game over:** Hitting an obstacle ends the run. Tap or press a key to try again.

## Controls

| Action        | Desktop              | Touch   |
|---------------|----------------------|---------|
| Hop forward   | Click, Space, ↑, W    | Tap     |
| Hop left      | ←, A                  | —       |
| Hop right     | →, D                  | —       |
| Hop backward  | ↓, S                  | —       |
| Start / Retry | Any of the above      | Tap     |

## Run locally

No build or install. Open the game in a browser:

```bash
# From the project folder, either open the file directly:
open index.html

# Or serve it (e.g. with Python 3):
python3 -m http.server 8000
# Then visit http://localhost:8000
```

Works in any modern browser; supports both mouse/keyboard and touch.

## Tech

- Single file: **HTML + CSS + JavaScript**
- **Canvas 2D** for rendering
- **localStorage** for best score
- No frameworks or build step

## Project structure

```
hopgame/
├── index.html   # Game (markup, styles, and logic)
└── README.md
```
