# open-chess
I made a chess app, now it's open source.


[README(1).md](https://github.com/user-attachments/files/36618636/README.1.md)
# ♟ justahobbyist (Formerly DrokkChess) OpenChess

A full-featured chess playground that lives in **one single HTML file**. No installs, no accounts, no server, no tracking. Open it in a browser and you get a real engine, bots to play, game review, a threat analyzer, Chess960, a chaos variant, and a pile of board and piece themes.

> **Live demo:** `https://justahobbyist.github.io/open-chess/`
> (replace with your GitHub Pages link)

---

## Table of contents

1. [Highlights](#highlights)
2. [Quick start](#quick-start)
3. [Playing a game](#playing-a-game)
4. [Play against bots](#play-against-bots)
5. [Engine analysis](#engine-analysis)
6. [Game review](#game-review)
7. [Threat and response analyzer](#threat-and-response-analyzer)
8. [Chess960](#chess960-fischer-random)
9. [Chaos mode](#chaos-mode)
10. [Setup position and FEN](#setup-position-and-fen)
11. [PGN import and export](#pgn-import-and-export)
12. [Clock, tournament and saved games](#clock-tournament-and-saved-games)
13. [Themes](#themes)
14. [Sound](#sound)
15. [Privacy](#privacy)
16. [Browser support](#browser-support)
17. [How it works](#how-it-works)
18. [Hosting it yourself](#hosting-it-yourself)
19. [Troubleshooting](#troubleshooting)
20. [Credits and licences](#credits-and-licences)
21. [License](#license)

---

## Highlights

- **Stockfish inside the page.** Strong analysis that runs locally in your browser, in a background worker so the board never freezes.
- **Five bots** from beginner to strong, each with its own personality and strength.
- **Game review** that labels every move (brilliant, mistake, blunder and more) and draws an evaluation graph.
- **Threat and response analyzer** that explains what your opponent can do after your move and how to answer it.
- **Chess960 (Fischer Random)** with all 960 starting positions and a custom back-rank editor.
- **Chaos mode**, a custom rule set with strange piece movement and capturable kings.
- **Position setup, FEN and PGN** import and export.
- **Opening names** shown as you play.
- **Dozens of board and piece themes**, plus several app colour schemes.
- **Autosave**, named saves, mini round-robin tournament and a chess clock.
- **Works offline.** Everything, including the engine, is embedded in the file.

---

## Quick start

**Option 1: just open it.**
Download `index.html` and double-click it. It opens in your default browser and works straight away.

**Option 2: use the hosted version.**
Open the GitHub Pages link above. Nothing to download.

**Option 3: serve it locally.**

```bash
git clone https://github.com/justahobbyist/open-chess.git
cd open-chess
python3 -m http.server 8000
# then open http://localhost:8000
```

No build step, no dependencies, no `npm install`.

---

## Playing a game

- **Move pieces** by dragging them or by tapping a piece and then its destination square. Both work with mouse and touch.
- **Premoves** are supported: queue a move while it is the opponent's turn.
- **Undo** takes back your last move. **Flip** turns the board around. **New game** resets everything.
- **Promotion** opens a small dialog where you choose the new piece.
- The **evaluation bar** next to the board shows who is ahead according to the engine.
- A **"latest move" panel** describes the move that was just played and how good it was.
- The **opening name** appears under the evaluation text whenever the position is a known opening.
- **Best move arrow** can be toggled to show the engine's suggestion on the board.
- Use the **Moves** tab for the full move list and the navigation buttons (first, back, forward, last). The left and right arrow keys step through the game as well.

### Special buttons

| Button | What it does |
| --- | --- |
| **Sound on/off** | Toggles move sounds and checkmate jingles. |
| **Engine on/off** | Turns Stockfish analysis on or off. |
| **Best move on/off** | Shows or hides the best-move arrow. |
| **Play by trust** | A joke mode that makes every piece look the same colour. Good luck. |
| **Save** | Stores the current game in your browser. |

---

## Play against bots

Open the **Bots** tab, choose to play **White**, **Black** or **Random**, then pick an opponent.

| Bot | Approx. Elo | Style |
| --- | --- | --- |
| 🐣 **Pip** | 300 | Just learning. Hangs pieces constantly. |
| 🦊 **Mira** | 600 | Beginner with some tactics. |
| 🐺 **Kaan** | 1200 | Solid club-level opponent. |
| 🦉 **Vera** | 1600 | Careful and hard to trick. |
| 🐉 **Atlas** | 2000 | Strong, uses the engine's strength limit. |

The two weakest levels are deliberately weakened by the app (limited depth and random mistakes). The upper levels use Stockfish's built-in strength limit. Elo values are approximate and are not official ratings.

---

## Engine analysis

The **Engine** tab gives you direct control over Stockfish:

- **Search depth** from 8 to 22. Deeper means stronger but slower.
- **MultiPV** from 1 to 5 shows several candidate moves at once.
- **Principal variation** shows the engine's expected line of play.
- **Candidate list** is clickable: click a move to draw it as an arrow.
- Analysis is **cancelled and replaced** automatically whenever the position changes.

Evaluations are approximate. Keep the page open while the engine thinks.

---

## Game review

Press **Game Review** (or open the **Review** tab) and run the review. The app analyses every move of the current game and classifies it:

- Brilliant
- Best / great
- Book (known opening theory)
- Good
- Inaccuracy
- Mistake
- Blunder

You also get:

- A **coach** panel that talks you through the key moments.
- An **evaluation graph** (from White's point of view) in the **Summary** tab.
- **Accuracy** percentages for both sides. These are approximate estimates based on evaluation loss and will not match other sites exactly.
- Move classification counts for White and Black.
- A **Why?** tab with explanations for moves, newest first.

---

## Threat and response analyzer

The **Threats** tab looks at the position after your move and answers practical questions:

- What can my opponent do now?
- What are their strongest threats?
- How should I respond?
- Why might they have played each candidate move?
- How can I counterattack or prevent the threat?

You can set the number of opponent candidate moves (1 to 5) and the analysis depth (8 to 18). Threat overlays on the board are a heuristic, not a proof of a forced threat.

---

## Chess960 (Fischer Random)

The **960** tab supports every legal Chess960 starting position.

- Enter a **position number from 0 to 959** (518 is the standard chess setup).
- Press the dice button for a **random** position.
- Or build your own **custom back rank** with the dropdowns. The app checks that the king sits between the rooks and the bishops are on opposite colours.
- A **preview** shows the position before you apply it.
- **Castling** works from any legal king and rook files. The king goes to the g or c file and the rook to f or d. Castle by moving your king onto its own rook, or onto its final square.
- The engine is automatically told to use Chess960 castling notation.
- Opening names are only shown in standard chess.

---

## Chaos mode

Chaos mode is a custom ruleset made for fun. Standard chess knowledge only half applies.

- **Pawn:** moves 1 forward, 2 straight in any direction, or jumps like a knight (move only). Captures any adjacent square. En passant works any time you step diagonally past an enemy pawn beside you. Promotes to a queen, rook, bishop, knight or an extra king.
- **No check.** Kings can be captured. Capturing a side's last king wins the game.
- **Bishop:** moves like a bishop plus a rook.
- **Knight:** moves like a knight, or 1 step in any direction.
- **Rook:** moves like a rook plus 1 diagonal step.
- **Queen:** unchanged.
- **King:** 1 step, or a knight jump to an empty square as an escape move.
- **Truce:** no captures or checks during the first 4 moves of each side.

Because Stockfish only understands normal chess, a simple built-in **chaos evaluator** is used instead while the mode is on.

---

## Setup position and FEN

Click **Setup position** to open the editor:

- Choose a piece and tap a square to place it. Use the eraser to clear a square.
- Set **side to move**, **castling rights**, **en passant square**, **halfmove clock** and **fullmove number**.
- Paste a **FEN** string and press **Load FEN**, or generate one with **Update FEN**.
- **Clear board** and **Starting position** buttons are there for quick resets.
- A valid position must contain exactly one king per side.

---

## PGN import and export

- **Export PGN** from the main buttons or the **PGN** tab.
- **Paste a PGN** into the PGN tab and press **Import & analyze** to load and review any game.
- Chaos mode games are exported with a custom variant tag.

---

## Clock, tournament and saved games

### Chess clock
Choose a preset (1+0, 3+2, 5+0 or 10+0), then **Start clock** and **Pause** from the main controls.

### Mini tournament
Enter player names, one per line, and generate a **round-robin** pairing table.

### Saved games
- The current game **autosaves** automatically and reopens when you come back.
- Press **Save** to keep a named copy.
- Saved games are listed in the **Saves** tab and can be reopened later.

All of this is stored in your browser's local storage, not on any server.

---

## Themes

Open the **Themes** tab to customise the look.

- **App colours:** Neon Mix, Emerald, Ocean, Crimson, Sunset, Black Gold, Candy and Daylight.
- **Board themes:** dozens of options, including plain colour boards (Desert Sand, Forest, Wine, Deep Sea, Ruby Night, Classic Brown and many more) and textured boards (wood, maple, marble, metal, leather, canvas and others).
- **Piece themes:** 16 open-licensed sets plus a plain text-symbols mode.
- **Piece colours:** switch between the default **red vs ice blue** look and the **original** colours of each set.

Your choices are remembered in your browser.

---

## Sound

Move, capture, check, draw and game-end sounds are included. Checkmate plays a short celebratory jingle, with a special longer one when the mate is a queen capturing on f7. The jingles are synthesised by the page itself, so there are no audio files to download.

Use the **Sound** button to mute everything.

---

## Privacy

- No account, no login, no analytics, no cookies.
- Nothing is sent to any server. The engine, opening book, sounds and artwork are all inside the file.
- Settings, autosaves and named saves live in your browser's local storage on your own device. Clearing site data removes them.

---

## Browser support

Works in current versions of Chrome, Edge, Firefox and Safari on desktop and mobile. It needs WebAssembly and Web Workers, which every modern browser has. The layout adapts to phone screens.

If audio does not play, interact with the page first (click or tap). Browsers block sound until the user does something.

---

## How it works

- **Single file.** HTML, CSS, JavaScript, the Stockfish WebAssembly engine, piece art, board textures and the opening database are all embedded.
- **Rules:** [chess.js](https://github.com/jhlywa/chess.js) handles legal moves and game state for standard chess. Chess960 and Chaos mode use custom rule code.
- **Engine:** [Stockfish.js](https://github.com/nmrugg/stockfish.js) runs in a worker thread, so analysis never blocks the interface.
- **Openings:** names are matched by position, so transpositions are recognised.
- **Accuracy and win chances:** computed from evaluation changes using a win-probability curve.
- **Audio:** move sounds are short clips. Checkmate jingles are generated in code with the Web Audio API.

---

## Hosting it yourself

### GitHub Pages
1. Rename the file to `index.html` and put it in the repository root.
2. Go to **Settings → Pages**.
3. Set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, then save.
4. Your app appears at `https://justahobbyist.github.io/open-chess/` after a minute or two.

### Any static host
Upload the single file to Netlify, Cloudflare Pages, Vercel or any web server. No configuration needed.

---

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Engine says "Starting engine…" for a long time | Wait a few seconds on first load. The engine is large. Try a hard refresh. |
| No sound | Click or tap the page once, check the **Sound** button, and check your device volume. |
| Saved games disappeared | Local storage was cleared, or you opened the file from a different address. Saves belong to one browser and one address. |
| Page is slow on a phone | Lower the engine depth, turn off MultiPV extras, or switch the engine off. |
| Opening names missing | They only show in standard chess, not in Chess960 or Chaos mode. |

---

## Credits and licences

This project stands on the work of many open-source authors. Thank you to all of them.

| Part | Author | Licence |
| --- | --- | --- |
| Stockfish chess engine | The Stockfish developers | GPLv3 |
| Stockfish.js (WebAssembly build) | Chess.com, LLC and contributors | GPLv3 |
| chess.js | Jeff Hlywa | BSD |
| Move sounds (sfx set) | Enigmahack, via Lichess | AGPLv3+ |
| Board textures | The Lichess authors and pirouetti | AGPLv3+ |
| Opening names | lichess-org/chess-openings | CC0 |
| Piece set: Letters | usolando | AGPLv3+ |
| Piece set: Pirouetti | pirouetti | AGPLv3+ |
| Piece set: Shapes | flugsio | CC BY-SA 4.0 |
| Piece set: Pixel | therealqtpi | AGPLv3+ |
| Piece set: MP Chess | M. Chupin | GPLv3+ |
| Piece set: Kiwen-suwi | neverRare | CC BY 4.0 |
| Piece set: Firi | J. Faure | CC BY 4.0 |
| Piece set: Totoy | K. Sen | CC BY 4.0 |
| Piece set: Glossy | RhosGFX | CC0 |
| Piece set: Classic | C. Burnett | GPLv2+ |
| Piece set: Merida | A. H. Marroquin | GPLv2+ |
| Piece set: Chessnut | A. Luengas | Apache 2.0 |
| Piece set: Celtic, Spatial, Fantasy | M. Monge | MIT |
| Piece set: Papercut | N. Anzarov | CC BY 4.0 |

Checkmate jingles, bots, Chaos mode, the interface and the rest of the app code were written for this project.

This project is not affiliated with Lichess, Chess.com or the Stockfish team. Names are used only to credit the people whose work is included.

---

## License

Released under the **GNU Affero General Public License v3.0**. See the [LICENSE](LICENSE) file for the full text.

In short: you can use, study, change and share it, including commercially, as long as you keep it open source under the same licence and keep the credits above.

---

Made by **ThyDrokk**. Have fun and may all your forks be checkmates. ♟
