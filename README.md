# Poker Tournament Timer

A single-page poker tournament clock. Designed to be glance-able from the bar:
big blinds, big numbers, big buttons.

## Features
- 15 min rounds, 10 min break button
- Start / pause, reset, +1 / -1 minute
- Previous / next round plus a dropdown to jump to any round
- Blind structure baked in (rounds 1-12) with "remove chips" notices
- Audio + vibration alert when a round ends
- Screen wake lock so the phone stays on
- State is saved to localStorage

## Keyboard shortcuts
- `Space` start / pause
- `R` reset countdown
- `B` toggle break
- `Arrow Left/Right` change round

## Hosting on GitHub Pages
1. Push this repo to GitHub.
2. Repo **Settings** > **Pages** > Source: **Deploy from branch**.
3. Branch: `main` (or whichever default), folder: `/ (root)`.
4. Your site will be at `https://<user>.github.io/<repo>/`.

No build step. It's just `index.html`.
