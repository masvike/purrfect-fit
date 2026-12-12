# Purrfect Fit

A cosy cat café block puzzle for the browser and the phone home screen: drag soft cushions onto the board and fill whole rows or columns to clear them.

- Three board sizes: Classic 8×8, Big 10×10, Giant 12×12
- Sleeping kittens: about one set of pieces in three brings a kitten asleep on a cushion; clear its line and it wakes up, scores 50 points (times the streak), leaps to an empty spot (marked with a paw) in the row or column closest to full and puts a cushion there; if that fills the line it clears too (Kitten combo), which can empty the board for a full clear, then joins your kitten album (24 breeds, some rarer than others)
- Your café cat: tap any kitten in the album to make it the cat next to the score
- Album reward: collect all 24 breeds to win the crowned Royal Gold kitten and unlock a sixth scene, Cat castle
- Big moves: clearing 3 or more lines at once shakes the board and rains paw prints
- Daily goals: 3 new goals each day; every goal brings a kitten, all three bring one more, and a kitten visits on your first move of each day
- Scenes: every full board clear moves to the next scene (Cat café, Rainy window, Sunny garden, Snowy window, Rooftop night) with its own cushion colours
- Scoring (following the published Block Blast breakdown): 10 points for every block in each cleared line (80 for one 8×8 line); +200 bonus for 5 lines in one move, +300 for 6 or more; clearing the whole board adds 360 (8×8; 560 on 10×10, 810 on 12×12); line points are multiplied by the streak; placing a piece scores nothing
- Streak: each move that clears a line raises the multiplier; it ends after 3 pieces in a row clear nothing
- Smart dealer: every new set of 3 pieces is checked by simulation before it is dealt. All 3 can always be placed; on a crowded board the set can clear at least one line; when the whole board can be cleared with the pieces, that set is always offered; on an empty board it often deals straight pieces that fill one row exactly, so the board can be cleared again right away
- Puzzle starts: about 1 new game in 3 begins with blocks already on the board; place the 3 pieces so the first two clear nothing and the last one (a 3×3 square or big corner) clears 3 rows and 3 columns at once
- While dragging, rows and columns that would clear take the piece colour and bounce
- Sounds and soft café background music made in the browser (no audio files), each with its own on/off button
- A cat next to the score reacts: a little bob when you place a piece, a happy jump on clears, worried when the board fills up, asleep at game over
- Games are saved: each board size keeps its game in progress when the app is closed
- The board sizes itself to the screen height, so the pieces stay in view on short screens
- Works offline once installed; new versions load on their own

## Install on a phone

The game runs from GitHub Pages at `https://masvike.github.io/purrfect-fit/`.

- **iPhone:** open the address in Safari → Share → Add to Home Screen
- **Android:** open it in Chrome → ⋮ menu → Install app

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game (HTML, CSS and JavaScript in one file) |
| `manifest.webmanifest` | App name, colours and icons for "Add to Home Screen" |
| `sw.js` | Service worker that caches the game for offline play |
| `icon-*.png` | App icons |
| `tools/build.py` | Adds the web-app tags to a plain game page |

When you change `index.html`, also bump `VERSION` in `sw.js` so installed copies pick up the update.
