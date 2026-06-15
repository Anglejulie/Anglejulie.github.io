# AGENTS.md

Static HTML/JS children's games — no build tooling, no framework, no dependencies.

## Files

| File | Description |
|---|---|
| `index.html` | Game hub / navigation |
| `rock-paper-scissors.html` | Rock Paper Scissors vs computer |
| `match-pairs.html` | Memory card matching (4x4 grid) |
| `guess-number.html` | Guess the number (1–100) |

## Running

Open any `.html` file directly in a browser. No server required.

## Conventions

- All UI text in Traditional Chinese (`zh-TW`)
- All logic in a single `<script>` block per file (no external files)
- Styles in a single `<style>` block per file
- Each game is self-contained, no shared code
- Game entrypoints: open `index.html`
