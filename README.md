# Elementile

A daily word puzzle where every answer is spelled with periodic table symbols — arrange tiles, crack the riddle, watch the elements light up.

## How to play

1. Read the riddle
2. Tap element tiles from the pool to place them in the word line
3. Correct tiles lock in with their category color — wrong tiles bounce back
4. Arrange all tiles in order to solve the puzzle

Each tile is a real chemical element. **Ac** contributes A-C, **Ti** contributes T-I — so **Ac|Ti|O|N** spells ACTION. Some tiles are decoys. The category tag (NM, TM, NG…) tells you the element type at a glance.

## 

python -m http.server 8080



Open `http://localhost:8080` in your browser.

## Project structure

| File            | Purpose                                                 |
| --------------- | ------------------------------------------------------- |
| `index.html`    | The game (single-file HTML/CSS/JS)                      |
| `puzzles.json`  | Generated puzzle data — loaded automatically if present |
| `curation.csv`  | Clue editing sheet (content pipeline)                   |
| `build_game.py` | Converts curation.csv into puzzles.json                 |
| `sheet.py`      | Builds the curation view from raw definitions           |

## Content pipeline
