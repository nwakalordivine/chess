# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A fully-playable two-player (hotseat) chess game implemented entirely in a single self-contained file, `chess.html` — HTML, CSS, and vanilla JavaScript with **no build step, no dependencies, and no framework**.

## Running & testing

- **Run:** open `chess.html` directly in a browser (e.g. `xdg-open chess.html`), or serve the folder with any static server (`python3 -m http.server`) and visit it. There is nothing to build or install.
- **Testing:** there is no automated test suite. Verify changes manually in the browser — check move generation, check/checkmate/stalemate detection, castling, en passant, and pawn promotion.

## Architecture

All game logic lives in the `<script>` block of `chess.html`. The design separates a pure, board-passing rules engine from a thin DOM rendering/interaction layer.

**State** (module-level `let` vars set in `init()`): `board` (8×8 array), `turn` (`'w'`/`'b'`), `selected`, `enPassant`, `castling`, `gameOver`.

**Board representation:** `board[row][col]` where `row 0` = rank 8 (black back rank) and `row 7` = rank 1. Pieces are single chars — **uppercase = white, lowercase = black** (`K`,`Q`,`R`,`B`,`N`,`P`). Empty squares are `''`. `GLYPH` maps these to Unicode chess symbols for display only.

**Move-generation pipeline** (the core to understand before editing rules):
1. `pseudoMoves(b, r, c, ep, cast)` — generates moves for one piece **ignoring** whether they leave the own king in check. Returns move objects `{r, c, ...flags}` where flags include `capture`, `double` (two-square pawn push), `enpassant`, `promote`, `castle`.
2. `applyMove(b, from, to, move)` — returns a **new** board (never mutates) with the move applied, handling promotion, en-passant capture removal, and rook relocation for castling.
3. `legalMoves(r, c)` — filters `pseudoMoves` by simulating each via `applyMove` and rejecting any that leave the mover's king attacked.
4. `attacked(b, r, c, by)` — square-attack test used both for check detection and for castling legality (king not in/through/into check).

**`makeMove(from, to, move)`** is the only function that commits a move to live state: it calls `applyMove`, then updates `castling` rights (king/rook moves and captures of rooks on their home squares), sets the `enPassant` target, and flips `turn`.

**Rendering/interaction:** `render()` rebuilds the entire board DOM each call, highlighting the selection, legal-move dots/capture rings, and a check indicator. `onClick(r, c)` drives select-then-move selection. `checkEnd()` calls `allLegalMoves(turn)` after each move to detect checkmate vs. stalemate and update the status line.

**Editing guidance:** keep the rules engine pure — functions that take a board `b` as their first argument must not read or mutate the module-level `board`/`turn`. Pawn promotion currently always auto-queens (see `pushPawn` and the `promote` flag); there is no promotion picker.

## Version control

This project is tracked in Git and pushed to GitHub (`origin` → `github.com/nwakalordivine/chess`, branch `main`). Commit and push meaningful changes at logical checkpoints with concise, imperative commit messages.
