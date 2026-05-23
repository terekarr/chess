# Chess Project

## What this is
A two-player chess game playable in the browser. Built as a single HTML file with vanilla JavaScript — no frameworks, no build step.

## Current status
- Step 1 done: Board drawn, all pieces placed in starting positions with coordinate labels
- Step 2 done: Click to select a piece, click to move
- Step 3 done: Full legal move rules — all pieces, castling, en passant, pawn promotion modal
- Step 4 done: Check highlighting (red king), checkmate and stalemate detection, status bar updates
- Step 5 done: Last-move highlight (amber squares), captured pieces display with material advantage, move sounds (Web Audio API — no files needed)
- Main menu added: choose "vs Player" or "vs Computer" before each game
- AI: minimax with alpha-beta pruning, 3-ply search, piece-square tables, auto-promotes to queen

## Stack
- Single file: `index.html`
- Vanilla HTML + CSS + JavaScript
- Pieces rendered with Unicode characters (no image files)
- Published via GitHub Pages

## Design decisions
- Two-player on the same screen (no AI opponent)
- No move timer
- No move history / notation
- Board colors: light `#f0d9b5`, dark `#b58863` (classic chess look)
- Promotion will show a modal to choose piece type (Q, R, B, N)
