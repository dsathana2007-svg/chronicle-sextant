# Chronicle Sextant

A five-level browser puzzle game prototype built in a navy, purple, and gold theme, featuring exploration, timeline deduction, ciphers, memory challenges, and logic puzzles.

> **Prototype notice:** There is no live multiplayer yet. Every player count shown in the Global Record Event is simulated, and the leaderboard uses sample rival scores alongside your local score.

## Levels

| Level | Name | Difficulty | Event Window | Stages |
| --- | --- | --- | --- | --- |
| 1 | The Awakening | Easy | 1:40 | Explore the dark hall and recover four sextant parts |
| 2 | The Lost Timeline | Medium | 2:30 | Timeline ordering, Caesar cipher, number sequence |
| 3 | The Forgotten Dimension | Hard | 2:30 | Rune song memory (4/5/6), vault sign recall |
| 4 | The Final Descent | Very hard | 4:00 | Lights-out cores, sand vessels, keepers' lock |
| 5 | The Chronicle Ultimatum | Expert | 5:00 | Reverse flash numerals, hard cipher, timeline, lights-out, lock |

## Game Modes

- **Start Game** — Play all five levels in order with progress and best scores saved locally in `localStorage`.
- **Practice Mode** — Jump into any level directly; nothing is recorded.
- **Global Record Event** — Solo rehearsal on a shared clock (15s lobby + fixed level windows, no pause) with simulated player counts.
- **Leaderboard** — Displays your total best score against sample rival entries on this device.

## Scoring Formula

`score = (level + 1) × 1000 + max(0, 600 - seconds × 2) - min(500, mistakes × 50)`

## Controls & Accessibility

- **Keyboard:** Arrow keys or `WASD` to move in the hall, `1–6` for runes, `Enter` to submit answers, `Esc` to pause (outside rehearsal events).
- **Touch / Mouse:** Full on-screen controls for every puzzle, including a directional pad and tap-to-pour glasses.
- Deterministic puzzle generation per run seed via a seeded PRNG (FNV-1a hash + Mulberry32).

## Run Locally

This app is bundled as a single self-contained HTML file (React 19). Open `index.html` directly in any modern web browser — no build step or server required.
