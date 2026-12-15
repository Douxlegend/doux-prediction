# Doux Prediction

Daily football previews, odds, lineups and suggestions, plus a personal bet tracker with stats and a shareable P&L card. Made by Doux (X @0xdoux, Telegram douxlegend).

Live at https://douxlegend.github.io/doux-prediction/

A static site: plain HTML, CSS and JavaScript, no server. Hosted on GitHub Pages from the root of the `main` branch.

## Files
- `index.html`: the whole site.
- `data.json`: all board content. The only file the daily and match-time updates change.
- `players.json`: optional free-licence player photos (`img/players/...`).
- `doux-logo.png`: the Doux logo (header, favicon, P&L card).
- `.nojekyll`: tells GitHub Pages to serve the files as they are.
- `CNAME` (add later): one line with the custom domain.

## Visitors' data
Each visitor's bets, notes, settings, profile picture and past runs are saved in their own browser (localStorage key `pb-account-v1`). Nothing is sent anywhere. Settings > Your data has Download backup and Restore from backup to move them between devices.

## How updates work
1. Read the current `data.json` from `main`.
2. Change only `data.json`, keeping the format in DATA-FORMAT.md. It must still parse as JSON.
3. Commit it to `main`. GitHub Pages republishes within a few minutes. The page re-reads `data.json` every 10 minutes, and every minute while a visitor has a game on.
4. This file is public: suggestions (kind "suggestion"), matches, results and `log` only. Keep Doux's own bets (kind "bet") and `old_log` out. Never delete existing suggestions or `results`.
