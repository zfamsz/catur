# ♞ Catur — Classic Chess

Play classic chess in your browser. One single HTML file, no install, no sign-in.

**Live demo:** https://zfamsz.github.io/catur/

## Play

- **vs Computer** — 3 levels: Easy, Medium, Hard. Play as White or Black.
- **2 Players** — pass-and-play on one screen.
- Tap a piece, then tap a destination. Legal moves are highlighted.

## Rules included

Full official rules: check, checkmate, stalemate, castling, en passant,
promotion (choose Queen / Rook / Bishop / Knight), 50-move rule,
insufficient material, and threefold repetition. Move list in standard
algebraic notation (SAN).

## Language

Interface in Bahasa Indonesia with an EN toggle.

## Files

- `index.html` — the whole game (engine + AI + UI), no dependencies
- `opengame.json` — OpenGame metadata

## Engine

The AI is a negamax search with alpha-beta pruning, piece-square tables,
and capture-first move ordering. The rules engine is covered by 21
automated tests (mate, stalemate, castling, en passant, promotion,
repetition, SAN).

© zfamsz. All rights reserved.
