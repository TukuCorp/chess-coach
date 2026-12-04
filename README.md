# chess-coach

Browser chess trainer that pairs a Stockfish engine with a Claude coach. Play a live game against the bot, or paste a PGN to review a finished game. The engine supplies evaluation and best lines; the coach turns them into short, plain-language advice framed from the player's side of the board.

```mermaid
flowchart LR
    App["App.jsx<br/>play and coach modes"]
    Game["useChessGame<br/>live board, bot moves, PGN"]
    Import["useImportedGame<br/>PGN parse, review board"]
    Analysis["useChessAnalysis<br/>on-demand engine lines"]
    SF["Stockfish 18 WASM worker"]
    Coach["CoachPanel"] --> Claude["services/claude.js"]
    Claude --> API["Anthropic API"]
    App --> Game
    App --> Import
    Game --> Analysis
    Import --> Analysis
    Analysis --> SF
    Analysis --> Coach
    Game --> Store["localStorage resume slot"]
```

## Features

- **Play mode.** Start as White or Black, play against Stockfish, with last-move highlighting, live PGN and a running evaluation bar.
- **Coach mode.** Paste a PGN from Lichess or elsewhere, step through the position and ask for coaching on it. The board is read-only in this mode.
- **On-demand analysis.** Engine lines are computed for the current position, not in the background, so the board never blocks on an old search.
- **Resume slot.** The live game, player colour and move list are saved to `localStorage` so a refresh does not lose the game.
- **Perspective-aware coaching.** Evaluations and advice are flipped for Black, so a positive number always favours the player.

## Layout

| Path | Contents |
|---|---|
| `src/App.jsx` | Mode switch, layout, import controls |
| `src/components/Board.jsx` | Chessboard and move input |
| `src/components/EvalBar.jsx` | Evaluation bar |
| `src/components/CoachPanel.jsx` | Coaching request and response |
| `src/components/GameControls.jsx` | New game, colour, save and resume |
| `src/components/PgnPanel.jsx` | Live or imported PGN |
| `src/engine/stockfish.js` | Worker wrapper, MultiPV search, `getBestMove()` |
| `src/hooks/` | Game state, analysis state, imported PGN state |
| `src/services/claude.js` | Anthropic client and coach prompt |
| `src/utils/` | Chess and game helpers, with unit tests |

## Run

```bash
npm install
npm run dev
```

Create `.env.local` with an Anthropic key for coaching:

```
VITE_ANTHROPIC_API_KEY=sk-ant-...
```

The engine works without the key; only the coach panel needs it.

```bash
npm test        # vitest
npm run build   # production build in dist/
```

## Deploy

Firebase Hosting serves `dist/` with a single-page rewrite:

```bash
npm run build
firebase deploy --only hosting
```

## Notes

- The Anthropic key is shipped to the browser by design, because this is a local personal tool. Use a key with a spending limit and do not reuse a production key. The SDK is initialised with `dangerouslyAllowBrowser: true`.
- Stockfish runs as a WebAssembly worker. The files in `public/stockfish/` must ship with the build.
- Deferred work is listed in `activeContext.md`: difficulty levels, takebacks, clocks and multiple save slots are not built.
