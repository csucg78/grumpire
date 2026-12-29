# Miriam's Grumpire ⚾😠

**MiLB home plate umpire accuracy, Double-A zone metrics, and ABS challenge tracker.**

Live site: **https://csucg78.github.io/grumpire/**

Grumpire grades Minor League Baseball home plate umpires pitch by pitch, using public MLB Stats API data. Where Hawk-Eye optical tracking is installed (Triple-A and the Single-A Florida State League), every taken pitch is checked against the rulebook strike zone. Double-A ballparks have no Hawk-Eye, so umpires there get outcome-based zone metrics and venue-normalized heatmaps instead. The site never makes up accuracy numbers for Double-A.

---

## Features

| View | Route | What it shows |
| --- | --- | --- |
| **Daily Slate** | `#/slate` | Every graded game on a date. Click a game for its scorecard: a strike-zone pitch plot, missed calls, ABS overturns, and ΔRE24 run impact. Double-A games show stringer-coordinate plots instead. |
| **Umpire Leaderboard** | `#/leaderboard` | Sortable season and level table (Tol Acc%, Raw Acc%, Missed, Mean Miss, ABS Overturns, Σ ΔRE24, CS%, K%, BB%, Runs/G, Ejections), with level filter, name search, min-pitch filter, and a photos-only toggle. |
| **🃏 Bad Umps** | `#/bad-umps` | Vintage trading cards of the worst umpires, rated in Miriams. The Hawk-Eye series ranks by lowest tolerance accuracy. The **Double-A Wild Zone & Chaos Edition** ranks by a zone-chaos score (explained below). |
| **Umpire Profile** (modal) | — | Multi-season and multi-level split tabs (All / AAA / AA / FSL), KPIs, a full game log that links to scorecards, and a 6×6 venue-normalized called-strike heatmap for Double-A. |
| **Player Profile** (modal) | — | MLB/MiLB headshot, bio, and external links, plus every pitch that player saw in the selected game. |

Extras: an optional ballpark organ that plays *Take Me Out to the Ball Game* in C harmonic minor (Web Audio), face-cropped Wikipedia umpire portraits, hover/tap tooltips with metric definitions, and Esc to close modals.

---

## Coverage

| Level | `sportId` | Tracking | Metrics |
| --- | --- | --- | --- |
| Triple-A (`AAA`) | 11 | Hawk-Eye (`pX`, `pZ`, `strikeZoneTop/Bottom`) | Full accuracy, ABS challenges, ΔRE24 |
| Double-A (`AA`) | 12 | Stringer Gameday pixels only (`coordinates.x/y`) | Outcomes + venue-normalized heatmap. Accuracy fields are always `null`. |
| Single-A FSL (`FSL`) | 14 | Hawk-Eye at equipped venues | Full accuracy, ABS challenges, ΔRE24 |

Seasons ingested: **2023–2026**. That's about 12,500 games and 298 umpires. Double-A is a sample of roughly 300 games per season. FSL games from venues without Hawk-Eye are skipped and cached in `site/data/.untracked_games.json`.

---

## Methodology

### Hawk-Eye levels (AAA, FSL)

For every **taken** pitch (call codes `C`, `B`, `*B`):

- **Signed margin.** This is the distance in inches from the ball's outer edge to the 2D zone rectangle. The rectangle is the 17″ plate (±0.708 ft) by the batter-specific `strikeZoneTop/Bottom`, and the ball radius is 1.47″. A margin ≤ 0 is a true strike. See `signed_margin_inches()` in [`pipeline/ingest.py`](pipeline/ingest.py).
- **Initial call.** If an ABS challenge overturned the call, the pre-challenge call is reconstructed so the umpire is graded on what they actually called.
- **Raw Acc%** is the share of correct initial calls.
- **Tol Acc% (±0.20″)** is accuracy with razor-thin pitches (|margin| ≤ 0.20″) left out.
- **Called Strike / Called Ball Acc** is accuracy split by the umpire's call.
- **Mean Miss** is the average |margin| on missed calls.
- **ΔRE24** is a count-weighted run-expectancy swing for each missed call. It uses a ball-vs-strike run-value table keyed by pre-pitch count.
- **ABS Overturns / Challenges** come from `reviewDetails` on the pitch or play.
- **Miriam Rating** runs from 1 to 5 Miriams based on accuracy. More Miriams means a grumpier (worse) umpire.

### Double-A (AA): no Hawk-Eye

> Double-A ballparks lack Hawk-Eye optical tracking, so `pX`/`pZ` are never populated. Grumpire **does not** fabricate rulebook coordinates or accuracy.

- `acc_pct`, `tol_acc_pct`, `consistency_pct`, `expected_accuracy_pct`, `favor_runs`, `re_impact`, `missed`, and `mean_miss_in` are always **`null`**. The UI shows them as **"—"** with an explanatory tooltip.
- Outcome metrics:
  - `called_strike_pct` = called strikes ÷ taken pitches
  - `k_pct` and `bb_pct` = per completed PA
  - `runs_per_game`
  - `ejections`
- **Venue-normalized heatmap.** Stringer pixel coordinates are z-scored per venue using the empirical mean and SD across all AA taken pitches at that park. The y-axis is inverted so that high pitches are positive. The z-scores are binned into a 6×6 grid over ±1.8 SD, and each cell shows the umpire's called-strike rate. It is a *relative* zone-shape picture, not a rulebook grade.
- **Bad Umps zone-chaos score** combines:
  - |CS% − 31.2% AA norm|
  - outer-ring (>1.2σ) called strikes
  - ejections
  - excess BB% and runs per game

### Level isolation

Aggregates are keyed by `(umpire, season, level)`. Each leaderboard row and profile carries `level_splits` (`AAA`, `AA`, `FSL`, plus the combined `HAWKEYE` = AAA + FSL). Profiles also carry `season_splits[year][level]`. Double-A games never dilute Hawk-Eye accuracy averages.

---

## Architecture

```mermaid
flowchart LR
  A["MLB Stats API<br/>schedule + feed/live"] --> B["pipeline/ingest.py<br/>process_game()"]
  B --> C["site/data/games/{gamePk}.json"]
  C --> D["rebuild_aggregates()"]
  D --> E["dates/YYYY-MM-DD.json"]
  D --> F["umpires/leaderboard[_YYYY].json"]
  D --> G["umpires/{id}.json"]
  D --> H["manifest.json"]
  E & F & G & H --> I["Static site<br/>index.html + app.js"]
  I --> J["GitHub Pages"]
```

There is no backend. A Python ETL writes static JSON, and a vanilla-JS single-page app reads it. There is no build step and no framework.

### Repository layout

```
grumpire/
├── pipeline/
│   ├── ingest.py           # Core ETL: per-game grading + aggregate rebuild (daily runs)
│   ├── backfill_2026.py    # Concurrent, rate-limited multi-season backfill
│   ├── fetch_avatars.py    # Wikipedia umpire photos → face-cropped avatars
│   └── face_crop.swift     # macOS Vision face detector used by fetch_avatars.py
├── site/
│   ├── index.html          # App shell, views, leaderboard table headers
│   ├── app.js              # All UI logic, routing, rendering, organ synth
│   ├── styles.css          # Ballpark-turf theme, trading cards, heatmap
│   ├── icon.png / favicon.png
│   └── data/
│       ├── manifest.json           # Years, dates, totals
│       ├── games/{gamePk}.json     # Per-game summary + pitch list
│       ├── dates/{date}.json       # Daily slate cards (no pitches)
│       ├── umpires/leaderboard.json, leaderboard_{year}.json
│       ├── umpires/{umpire_id}.json  # Profile: splits, heatmap, game log
│       └── avatars/{id}.png, index.json
├── .github/workflows/grumpire.yml  # Daily ingest + Pages deploy
└── requirements.txt
```

### Data schema (highlights)

**`games/{gamePk}.json`**: game header fields (`level`, `venue_id`, teams, runs, `umpire_id/name`), outcome counts, and accuracy fields (`null` for AA), plus `pitches[]`:

| Field | Hawk-Eye | AA |
| --- | --- | --- |
| `inn`, `cnt`, `bat`, `pit`, `init` | ✓ | ✓ |
| `px`, `pz`, `pzn`, `szt`, `szb`, `true`, `ok`, `margin_in`, `err_in`, `chal`, `ovt`, `re` | ✓ | — (`null`) |
| `gx`, `gy` (stringer px), `nx`, `ny` (normalized) | — | ✓ |

---

## Running locally

Requirements: Python 3.10+. macOS is needed only for avatar face-cropping.

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt

# Serve the site
.venv/bin/python -m http.server -d site 8080
# → http://localhost:8080/#/leaderboard
```

### Ingesting data

```bash
# Daily: yesterday (US Eastern), all three levels
.venv/bin/python pipeline/ingest.py

# A specific date range ending on --date
.venv/bin/python pipeline/ingest.py --date 2026-08-15 --days-back 7 --sport-ids 11,12,14

# Concurrent backfill over a window
.venv/bin/python pipeline/backfill_2026.py --start 2026-04-01 --end 2026-09-25 --sport-ids 11,14 --workers 10 --rps 12

# Multi-season Double-A sample (300 games/season, evenly spaced)
.venv/bin/python pipeline/backfill_2026.py --years 2023,2024,2025,2026 --sport-ids 12 --max-per-year 300 --workers 20 --rps 25

# Rebuild aggregates only (no network)
.venv/bin/python -c 'from pathlib import Path; from pipeline.ingest import rebuild_aggregates; rebuild_aggregates(Path("site/data"))'
```

`backfill_2026.py` skips games already on disk and known untracked venues. Pass `--force` to re-fetch. It retries 429 and 5xx responses with exponential backoff and enforces a global requests-per-second ceiling.

### Umpire avatars (macOS)

```bash
.venv/bin/python pipeline/fetch_avatars.py
```

This compiles `face_crop.swift` to `/tmp/face_crop`, downloads verified Wikipedia umpire portraits, crops around the face with Apple Vision, and writes `site/data/avatars/`. Umpires without a photo get a generated cap-and-initials SVG badge.

---

## Deployment

- **GitHub Actions** ([`.github/workflows/grumpire.yml`](.github/workflows/grumpire.yml)): runs daily at 10:15 UTC. It ingests yesterday's AAA, AA, and FSL games, commits `site/data`, and deploys `site/` to Pages. It can also be triggered manually with `target_date` and `days_back`.
  > Pushing workflow files requires a token with the `workflow` scope. If your token lacks it, keep `.github/` untracked and deploy manually as shown below.
- **Manual deploy** (publishes the `site/` subtree to the `gh-pages` branch):
  ```bash
  git push origin main
  TREE=$(git rev-parse main:site)
  COMMIT=$(git commit-tree "$TREE" -p origin/gh-pages -m "Deploy site")
  git push origin "$COMMIT":refs/heads/gh-pages
  ```

---

## Caveats

- Hawk-Eye zone tops and bottoms come from the API's per-batter `strikeZoneTop/Bottom`, which can differ from the official ABS zone definition.
- ΔRE24 uses a fixed linear count table, not a full base-out state model.
- Double-A stringer coordinates are hand-logged and vary by venue and stringer. The heatmaps are relative and should not be read as rulebook accuracy.
- Ejection counts come from play-event text and may include ejections the home plate umpire didn't make.
- Data comes from the public MLB Stats API. This project has no affiliation with MLB or MiLB.

---

## Credits

Built for Miriam, who disapproves. 😠
