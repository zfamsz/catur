# ♞ Catur — Classic Chess

Play classic chess in your browser. One single HTML file, no install, no sign-in.

**Live demo:** https://papan-catur.pages.dev/ · also on GitHub Pages: https://zfamsz.github.io/catur/

**Version: v9** — green board (light #eeeed2 / dark #769656) so white pieces stay visible; per-piece move sounds, check/checkmate/draw announcement banners, and an explanation when a capture isn't legal.

## Play

- **vs Computer** — 3 levels: Easy, Medium, Hard. Play as White or Black.
- **2 Players** — pass-and-play on one screen.
- Tap a piece, then tap a destination. Legal moves are highlighted; captures show a ring.
- **Piece guide** — tap a piece to see its name and how it moves.
- **Sound effects** — every piece move has a sound (each piece type a slightly
  different tone), plus distinct sounds for capture, check, checkmate, draw,
  castling and promotion (WebAudio, no files), with a mute toggle.
- **Event announcements** — check, checkmate and draws get a prominent banner
  ("Checkmate! The king has no escape — White wins."), not just the status line.
- Tapping an enemy piece that can't be captured explains why instead of failing silently.

## Rules included

Full official rules: check, checkmate, stalemate, castling, en passant,
promotion (choose Queen / Rook / Bishop / Knight), 50-move rule,
insufficient material, and threefold repetition. Move list in standard
algebraic notation (SAN).

## Language

Interface in English (default) with an ID toggle.

## Files

- `index.html` — the whole game (engine + AI + UI), no dependencies
- `opengame.json` — OpenGame metadata

## Engine

The AI is a negamax search with alpha-beta pruning, piece-square tables,
and capture-first move ordering. The rules engine is covered by 21
automated tests (mate, stalemate, castling, en passant, promotion,
repetition, SAN).

© zfamsz. All rights reserved.
