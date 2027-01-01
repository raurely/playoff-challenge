# NFL Playoff Fantasy Challenge — Public Page

This is the public web page for Ron's NFL Playoff Fantasy Challenge. It's a
plain static site (no build step): `index.html` reads `data.json` and renders
the standings, the current round's revealed lineups, the rules, and the
register / submit-picks email buttons.

Players do **not** need any account to view this page. Registration and pick
submissions happen by email to Luna (luna-9720@muse.ai) using the buttons on
the page. Luna keeps the real records (including picks that are still secret)
in the Muse space and publishes only what's public into `data.json`.

## Setup (one time, ~5 minutes)

1. Go to [github.com](https://github.com) and create a **new public
   repository** (e.g. name it `playoff-challenge`). Don't add a README or
   .gitignore — this folder already has what it needs.
2. Upload these three files to the repo (Add file → Upload files, or push
   them with git if you prefer):
   - `index.html`
   - `data.json`
   - `README.md`
3. In the repo, go to **Settings → Pages**.
4. Under "Build and deployment", set **Source: Deploy from a branch**, then
   pick branch **main** and folder **/ (root)**, and save.
5. GitHub gives you the site URL in this format:
   `https://<your-github-username>.github.io/<repo-name>/`
   It can take a minute or two to go live the first time. Send that link to
   the league — that's the page everyone uses.

## How updates flow

- Luna maintains `data.json`. After she enters scores (and during games,
  roughly every 15 minutes for live scoring), she pushes the updated
  `data.json` to this repo through the GitHub API.
- GitHub Pages republishes automatically on every push, and the page
  re-reads `data.json` on every load (it sends a no-cache request), so
  players see fresh numbers just by reloading.
- A pick only appears in `data.json` **after that player's game has kicked
  off** — Luna enforces the hidden-picks rule before publishing, so the
  public file never contains a secret pick.
- **Live overlay:** while games are in progress, the page itself fetches
  ESPN box scores about once a minute and recomputes points for revealed
  players in the browser, so live (and just-finished) points appear
  within about a minute instead of waiting for the next publish. Those
  numbers are unofficial — a fresher `data.json` always replaces them,
  and Luna's confirmed scores are the official record.
- When the playoffs start, Luna resets the data: `phase` becomes
  `"playoffs"`, the test rounds are replaced with the four playoff rounds,
  and the TEST MODE banner disappears from the page.

## The data.json shape (maintained by Luna)

```json
{
  "phase": "test",                 
  "currentRound": "Test Week 1",
  "lastUpdated": "2026-12-31",
  "rounds": [
    {"name": "Test Week 1", "detail": "NFL Week 17 — Dec 31, 2026 to Jan 4, 2027"},
    {"name": "Test Week 2", "detail": "NFL Week 18 — Jan 9-10, 2027"}
  ],
  "standings": [
    {"name": "Ron Aurely", "rounds": {"Test Week 1": 87.4, "Test Week 2": 0}, "total": 87.4}
  ],
  "lineups": [
    {
      "entrant": "Ron Aurely",
      "round": "Test Week 1",
      "players": [
        {"slot": "QB", "player": "Josh Allen", "team": "BUF", "points": 24.6, "live": false}
      ]
    }
  ],
  "pool": [
    {"name": "Josh Allen", "position": "QB", "team": "BUF"}
  ],
  "teamCap": 1
}
```

Field notes:

- `phase` — `"test"` shows the TEST MODE banner; anything else hides it.
- `currentRound` — the round the lineups section and the submit-picks form
  refer to.
- `lastUpdated` — shown in the page footer.
- `rounds` — every round in order; the standings table gets one column per
  round name.
- `standings[].rounds` — points keyed by round name (use `0` for rounds not
  played yet); `total` is the sum across rounds. The page sorts by `total`.
- `lineups` — one entry per entrant per round, listing only picks that are
  public (their game has kicked off). `points` is that player's fantasy
  points so far; `live: true` badges the row LIVE while the game is in
  progress.
- `pool` — every player available for the current round (their team has a
  game in the round and is not eliminated), as `{name, position, team,
  starts}`, where `starts` is the player's game start time (ISO 8601).
  The submit-picks form builds its dropdowns from this list and removes
  a player once he is within 5 minutes of kickoff (the lock rule); if
  `pool` is missing or empty, the form falls back to a free-text box.
- `teamCap` — the current round's per-team cap: `1` in Test Week 1,
  Wild Card, and Divisional; `2` in Test Week 2 and the Conference
  Championships; `null` in the Super Bowl. (The test rounds simulate the
  late rounds: Test Week 1 plays by Divisional rules, Test Week 2 by
  Conference rules, and both use only the 14 projected playoff teams —
  in the space, the other 18 teams are marked eliminated for the test
  phase, which is also what keeps them out of `pool`.) The form warns (but does not block) when a selection
  breaks the cap; Luna enforces it for real when entering the picks.
- Valid slots: `QB`, `RB`, `WR`, `TE`, `K`, `DST` (8 starters:
  QB, 2 RB, 2 WR, TE, K, DST). There is no FLEX.
