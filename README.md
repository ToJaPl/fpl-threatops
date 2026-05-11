# FPL Threat Detection Engine

Live league intelligence for Fantasy Premier League.

This starter app gives you a local dashboard that pulls public FPL API data and turns your mini-league into a threat-detection view:

- Live gameweek points
- Rank movement against current league standings
- Projected points from players still to play
- Threat meter for rivals who can overtake you
- Captain punishment alerts
- Transfer-cost impact
- Differential finder
- Smart-alert feed

It runs with Python only. No npm install. No database. No API key.

## Quick Start

From this folder:

```powershell
python -m app.server
```

Then open:

```text
http://127.0.0.1:8765
```

Enter:

- Your FPL team ID

The app will fetch your profile, discover your classic leagues, and auto-pick a league to analyse. You can then switch league from the league cards/dropdown.

Then press **Load Live Intel**.

## Finding Your IDs

Your FPL entry ID is in URLs like:

```text
https://fantasy.premierleague.com/entry/1234567/event/1
```

You no longer need a league ID for the normal flow, but league IDs still work as an optional override. A league ID is in URLs like:

```text
https://fantasy.premierleague.com/leagues/123456/standings/c
```

## What It Calculates

The app fetches these public FPL endpoints:

- `/api/bootstrap-static/`
- `/api/event/{event_id}/live/`
- `/api/fixtures/?event={event_id}`
- `/api/leagues-classic/{league_id}/standings/`
- `/api/entry/{entry_id}/`
- `/api/entry/{entry_id}/history/`
- `/api/entry/{entry_id}/event/{event_id}/picks/`

## Public Deployment

This repo includes deployment files:

- `Dockerfile`
- `render.yaml`
- `DEPLOY.md`
- `/healthz` health check

See `DEPLOY.md` for the exact deployment flow.

The projection is intentionally pragmatic:

- Current points use live element points and pick multipliers.
- Remaining projection uses `ep_next` as the baseline expected points for players whose team still has an unfinished fixture.
- Threat level compares your projected total against rivals' projected totals.

FPL's final autosub and bonus processing can change after matches finish, so treat this as live intelligence rather than official scoring.

## Discord Bot Path

The dashboard and Discord bot should share `app/threat_engine.py`.

Next commands to add:

- `/gw-summary`
- `/rival-watch`
- `/captain-punish`
- `/live-rank`

A bot skeleton lives in `bot/discord_bot.py`.

## Project Layout

```text
app/
  fpl_client.py       Public FPL API client
  threat_engine.py   Dashboard calculations and alerts
  server.py          Local HTTP server and API
bot/
  discord_bot.py     Optional Discord bot skeleton
web/
  index.html
  styles.css
  app.js
```
