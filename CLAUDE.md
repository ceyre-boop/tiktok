# Seattle 2026 game tracker

Mobile-first static fan site: next game with a countdown, upcoming games, past results.
No framework, no build step, no tests.

- Page (HTML, CSS and JS inline): [index.html](index.html)
- Season data (the only file to edit after each game): [games.json](games.json)
  - Add `"us"` and `"them"` scores to a game to turn it into a result. Add `"ot": true` for overtime.
  - Set `"kickoff"` (ISO with a PT offset) once a time is announced. Bump `"updated"`.
  - Record, next game and tabs are all computed from this file.
- Live scores: on game day the page polls ESPN's public scoreboard API every 30s (`checkLive` in index.html)
  (15s while a game is live) and shows the score, clock, time left, down and last play on the ticket.
  When Seattle's score goes up, a full-screen confetti celebration plays (`party`). Preview it with `/#demo`. Every page load also plays an intro version (Game on / Seattle wins / Game day).
  Confetti is skipped when the device has Reduce Motion on. A final from ESPN only lives in the viewer's browser; still add it to games.json.

## Run locally
`bunx serve -l 4317 .` and open http://localhost:4317 (page fetches games.json, so file:// won't work).

## Deploy
- Vercel project `taboost/tiktok`. Production: https://tiktok-virid-xi.vercel.app
- `vercel --prod --yes` from the repo root. Rollback: `vercel rollback`.
- GitHub: origin `ceyre-boop/tiktok`, branch main.
