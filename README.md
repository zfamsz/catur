# Catur

A single-file chess game against the computer, with full rules and an Indonesian/English toggle.

## How to play

You play White. Tap or click one of your pieces, then tap the square you want to move to. Legal moves are highlighted. Pawns promote to a queen automatically. Use the "Main lagi / Play again" button to start a new game.

- Phone: tap a piece, then tap the destination square.
- Keyboard: no keyboard controls; mouse or touch only.

## Features

- Full chess rules: castling, en passant, pawn double-step, promotion, check, checkmate, and stalemate detection.
- Moves that would leave your king in check are not allowed.
- Simple computer opponent that prefers captures and checks.
- Captured pieces are shown.
- Indonesian/English language toggle (default Indonesian), saved in the browser.
- WebAudio sound effects (select, move, capture, check, win/lose) with a mute button 🔊/🔇, saved in the browser. Sound starts after the first interaction, as browsers require.

## Run it

Open `index.html` in any modern browser. No build step, no server needed.

## Tools

Built as a single HTML file with plain HTML, CSS, and JavaScript (DOM grid, no canvas). No build step and no external assets.

JetBrains tooling will be used for the final polish once the All Products Pack license from the hackathon is received. It has not been used yet, so there is no `.idea`/`.junie` evidence in this package at this stage.

## AI disclosure

Built with the help of Youra, an AI agent, under the direction of zfamsz. Game concept, direction, and final decisions are zfamsz's.

## License

MIT License. Copyright (c) 2026 zfamsz.
