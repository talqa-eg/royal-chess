# ROYAL CHESS

**PLAY SMART. THINK ROYAL.**

Stage 1 of the ROYAL CHESS platform: a complete, playable chess web app that installs as a PWA.

## What is in this build

- **Full legal chess rules** (own engine, `src/js/rules.js`): castling (both sides, all conditions), en passant, promotion to all four pieces, check/checkmate, stalemate, threefold repetition, fivefold repetition, 50-move rule, 75-move rule, insufficient material, resign and draw by agreement. SAN, FEN and PGN in and out. Validated by perft suites (start position depth 1-4 = 20 / 400 / 8902 / 197281, Kiwipete depth 1-3 = 48 / 2039 / 97862, and three further standard positions).
- **Stockfish** in a Web Worker (`stockfish.js`, Stockfish 10 asm.js build, GPLv3 - see `LICENSE-stockfish.txt`), six levels from Beginner to Maximum, plus position analysis with MultiPV lines, a hint button, and full-game review that grades every move (brilliant / best / good / inaccuracy / mistake / blunder), reports accuracy and shows the better line. If the worker cannot start, a small built-in search takes over and the UI says so.
- **Play modes**: player vs computer (six levels, rated or training), two players on one device, with or without a clock (Bullet 1+0, 2+1, Blitz 3+2, 5+3, Rapid 10+0, 15+10, Classical 30+0, increments supported).
- **Six themes** (Luxury, Neon, Classic, Minimal, Dark, Light) plus customisation of piece set, board shape, square colours, background, sound pack and volume, animations, 2D/3D perspective and coordinates. Settings are saved per account.
- **Academy**: 21 interactive bilingual (Arabic/English) lessons across three levels, each with a real board you move on and short quizzes.
- **Puzzles**: 44 puzzles (mate in one, and knight-fork tactics) generated and machine-verified by `scripts/build-puzzles.mjs`, with a daily puzzle, points, streaks and explanations. Progress is saved per account.
- **Local accounts**: sign up, sign in, recovery code, PBKDF2-SHA256 password hashes (never plaintext), avatar, display name, Elo rating, W/L/D, game history with PGN, performance stats, achievements, academy and puzzle progress. Accounts live in this browser's local storage in stage 1.
- **PWA**: manifest + service worker, installable, works offline after the first load.

## Not in stage 1 (stages 2 and 3)

Online multiplayer, server-side move validation, Supabase/PostgreSQL, the admin panel, and the Android (Capacitor) build. The UI never presents any of these as working.

## Run it locally

```bash
npm install
npm run build      # bundles src/ into dist/
npm run serve      # serves dist/ on http://127.0.0.1:8099
```

Open the printed URL. `dist/` is a plain static folder: any static host can serve it.

## Tests

```bash
npm test                          # rules, store, academy and puzzle data (36 tests)
node scripts/build-puzzles.mjs    # regenerates the verified puzzle database
node scripts/browser-check.mjs    # drives the built app in headless Chrome
```

## Layout

```
src/index.html, style.css, sw.js, manifest.webmanifest
src/js/rules.js        chess rules engine (perft-tested)
src/js/engine.js       Stockfish worker wrapper, levels, review and grading
src/js/store.js        accounts, settings, ratings, achievements
src/js/board.js        board rendering (2D/3D, drag and click)
src/js/app.js          router, views, game controller
src/js/content/        academy lessons and the verified puzzle database
tests/                 node:test suites
scripts/               build, puzzle generator, local server, browser checks
engine/                Stockfish worker build (GPLv3)
```

Engine output is analysis, not an official judgment of a player's quality.
