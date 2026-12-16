<div align="center">

<img src="assets/banner.svg" alt="PuckAPI MCP Server" width="100%">

<br>
<br>

**The hockey data API.** Stats, odds, and everything between.<br>REST API and MCP server. Free to start.

<br>

[![License: MIT](https://img.shields.io/badge/License-MIT-10b981.svg?style=flat-square)](LICENSE)
[![Tools](https://img.shields.io/badge/tools-42-10b981?style=flat-square)](#available-tools)
[![Seasons](https://img.shields.io/badge/seasons-16+-10b981?style=flat-square)](#data-coverage)
[![Skills](https://img.shields.io/badge/skills-16-10b981?style=flat-square)](https://github.com/sports-data-hq/sportsdatahq-skills)
[![PuckAPI MCP connector](https://glama.ai/mcp/connectors/io.github.noahowsh/puckapi/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.noahowsh/puckapi)

[Quick Start](#quick-start) · [Tools](#available-tools) · [Data](#data-coverage) · [Pricing](#pricing) · [REST API](#rest-api)

</div>

<br>

## First call in plain Python

No package needed: standard library only. Set `PUCKAPI_API_KEY` to your key (free at https://puckapi.com/signup) and run this. `get_standings` costs 2 credits.

```python
import json, os, urllib.request

req = urllib.request.Request(
    "https://mcp.puckapi.com/v1/get_standings",
    data=json.dumps({}).encode(),
    headers={"x-api-key": os.environ["PUCKAPI_API_KEY"], "content-type": "application/json"},
)
with urllib.request.urlopen(req) as resp:
    data = json.load(resp)["data"]
    print("credits left:", resp.headers["x-credits-remaining"])
rows = next(v for v in data.values() if isinstance(v, list))
for row in rows[:5]:
    print(row)
```

Every tool works the same way: POST https://mcp.puckapi.com/v1/<tool>, JSON in, `{"data": ...}` out, with `X-Credits-Used` and `X-Credits-Remaining` headers.

## PuckAPI at a glance

- NHL data and odds API: NHL and PWHL stats, play-by-play, expected goals and odds. REST API and MCP server. Free to start.
- 42 tools (41 on the free plan; get_prop_projections needs a paid plan). Each call costs 1 to 25 credits; the table below has every price.
- Free: 500 credits every month, no card. Plans: Starter $19/month (10,000 credits), Pro $49/month (30,000 credits), Scale $149/month (125,000 credits), Business $299/month (300,000 credits). Top-ups: 400 credits per $1, from $5.
- MCP server: https://mcp.puckapi.com/mcp?key=YOUR_API_KEY (or the key in an `x-api-key` header; Claude and ChatGPT connect with a sign-in instead)
- REST: POST https://mcp.puckapi.com/v1/<tool> with your key in an `x-api-key` header and the arguments as a JSON body.
- Python: `pip install puckapi`. JavaScript: `npm install puckapi-client`
- Play-by-play events: 6,900,000+. Every event since 2010-11, with coordinates, strength state and the players involved where the event has them.
- Games: 23,000+. Regular season, playoffs, and preseason across supported seasons.
- Odds records: 191,000+. Moneyline, puck line and total by sportsbook for every regular-season and playoff game from 2019-20, about 16 to 18 books a game from 2020-21 to 2023-24 and 8 since.

| Credits | Tools |
| --- | --- |
| 0 | get_standings, get_schedule, get_game_detail, get_season_file |
| 1 | get_data_status, list_teams |
| 2 | search_players, get_injuries |
| 5 | get_team_stats, get_games, get_player_stats, get_goalie_stats, get_skater_season_stats, get_player_game_log, get_fantasy_points, get_line_at_time, get_line_vs_close, get_rest_and_travel, get_starting_goalies, get_game_probabilities, get_strength_of_schedule, get_predictions, get_playoff_projections |
| 10 | get_head_to_head, get_odds, get_player_props, get_prop_history, get_prop_movement, get_market_odds, get_prop_probabilities, get_fair_prices, get_plays, get_shot_map, get_shifts, get_situation_time, get_lines, get_alt_lines |
| 25 | get_line_movement, get_prop_correlation, get_prop_backtest, get_book_accuracy, get_prop_projections (paid plans) |

- get_player_props: 10 credits a game before it starts and 20 once it has been played (accounts opened before October 30 2026 pay 10 for every game).
- get_prop_history: 10 credits for every 25 games already played that a call covers, and at least 10 a call (accounts opened before November 1 2026 pay 10 a call).

```
You:    "What were last night's NHL scores?"
Claude: [calls get_games → returns scores, periods, shots, goals]

You:    "Show me the line movement on the Sabres game"
Claude: [calls get_line_movement → opening line, current line, timestamps, book-by-book]

You:    "Compare McDavid and MacKinnon this season"
Claude: [calls get_player_stats x2 → side-by-side goals, assists, points, TOI, shooting %]
```

## Try it now, no key

- **A free season of hockey data:** the last completed season as CSV (games, standings, player season totals and our ratings). [Download the zip](https://github.com/PuckAPI/mcp/releases/download/season-pack/puckapi-season-pack.zip) or browse [what's in it](data/README.md).
- **Open it in Colab:** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/PuckAPI/mcp/blob/main/notebooks/puckapi-season-pack.ipynb) loads the pack and answers three questions in a minute.
- **Ask Claude without a key:** install the skills below; `season-pack-offline` answers from the pack until you connect.

**With a free key it does far more:** every earlier season, today's games, play-by-play, lineups, odds and player props with their history and movement, and every skill below running on live data. [Get a free key](https://puckapi.com/signup?utm_source=github&utm_medium=readme&utm_campaign=puckapi-try-now): 500 credits a month, no card.

## Skills

15 Claude skills for hockey ship in this repo, plus 10 analytics skills for models, backtests, calibration and comparing a model with the market. Every number in an answer comes from a live PuckAPI tool call, and odds are information only: no stakes, no picks.

Claude Code:

```
/plugin marketplace add PuckAPI/mcp
/plugin install nhl-data@puckapi
/plugin install sports-analytics-core@puckapi
```

Codex: `codex plugin marketplace add PuckAPI/mcp`. Any agent that reads skills: `npx skills add PuckAPI/mcp`.

| Skill | What it does |
|---|---|
| `nhl-advanced-stats` | Corsi, Fenwick, xG, PDO, GSAx and the rest explained, with real numbers on request |
| `nhl-daily-slate` | Tonight's slate: each game's market probability beside our model, ranked by the gap |
| `nhl-dfs-lineup` | Build a lineup under the cap from your salary file, with line and power-play stacks |
| `nhl-fantasy-streamers` | Who to stream: games in the window, goalie start share, ice time and power-play role |
| `nhl-game-preview` | One-page preview: records and rest, the goalie matchup, key stats and the market probability |
| `nhl-goalie-gsax-report` | Goalie quality on shot-quality numbers: GSAX, high-danger save rate, rolling form, workload and tandems |
| `nhl-odds-explorer` | Prices across books as implied and fair probability, with line movement |
| `nhl-player-props-research` | Prop lines by sportsbook, the player's record against his line and movement, as information |
| `nhl-player-scouting` | Player search, season stats, game logs, per-game rates and multi-season trends |
| `nhl-playoff-simulation` | Playoff chances by simulation from the standings, the schedule left and team ratings |
| `nhl-puckapi-tools` | Picks the right PuckAPI tool for a request and keeps track of credit cost |
| `nhl-totals-model` | A calibrated total-goals model for a game, compared with the market total as probability |
| `nhl-war-gar` | Player value from shift data: RAPM ridge regression toward WAR and GAR |
| `nhl-xg-model` | Train an expected-goals model on shot locations and events, with walk-forward validation |
| `nhl-xg-report` | The expected-goals story of a team or game: who deserved to win, and finishing against expected |

The analytics skills: `backtesting`, `data-pipeline`, `elo-engineering`, `feature-engineering`, `market-vs-model`, `model-building`, `prediction-tracker`, `probability-calibration`, `season-pack-offline`, `visualization`.

Real answers on live data, with the credits each used: [example answers](https://github.com/sports-data-hq/sportsdatahq-skills/tree/main/docs/examples/nhl).

All nine sports' skills live in [sports-data-hq/sportsdatahq-skills](https://github.com/sports-data-hq/sportsdatahq-skills). The copies here are synced from there, so please open issues and pull requests there.

## Quick Start

**Claude Desktop** -- add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "puckapi": {
      "url": "https://mcp.puckapi.com/mcp?key=YOUR_API_KEY"
    }
  }
}
```

**Claude Code** -- one command:

```bash
claude mcp add --transport http puckapi \
  "https://mcp.puckapi.com/mcp?key=YOUR_API_KEY"
```

**Other MCP clients** -- any client supporting Streamable HTTP:

| Setting | Value |
|---------|-------|
| URL | `https://mcp.puckapi.com/mcp?key=YOUR_API_KEY` |
| Transport | Streamable HTTP |

<sub>Also accepts `Authorization: Bearer` or `x-api-key` headers. Connecting and listing tools works without a key; calling a tool needs one.</sub>

**Get your free key** at [puckapi.com](https://puckapi.com?utm_source=github&utm_medium=readme&utm_campaign=puckapi-mcp) -- 500 credits, no credit card.

---

## Starter projects

- [nhl-xg-model](https://github.com/sports-data-hq/nhl-xg-model): a season of shot locations to a calibrated expected-goals model, in one Python script.

## Use it in

- **Claude, ChatGPT, Cursor, VS Code, Gemini CLI, Grok, Perplexity, Le Chat:** add `https://mcp.puckapi.com/mcp` as a remote MCP server. Step-by-step for each: https://puckapi.com/mcp?utm_source=github&utm_medium=readme&utm_campaign=puckapi-mcp
- **Cursor:** the [SportsDataHQ plugins for Cursor](https://github.com/sports-data-hq/sportsdatahq-cursor-plugins)
- **Google Sheets:** `=SDHQ("puckapi","list_teams")` fills a live table: https://sportsdatahq.com/sheets?utm_source=github&utm_medium=readme&utm_campaign=puckapi-mcp
- **Claude Code skills:** [16 free hockey skills](#skills), part of [sports-data-hq/sportsdatahq-skills](https://github.com/sports-data-hq/sportsdatahq-skills)
- **REST:** `POST https://mcp.puckapi.com/v1/<tool>` with an `x-api-key` header: https://puckapi.com/docs?utm_source=github&utm_medium=readme&utm_campaign=puckapi-mcp

## Available Tools

42 tools. Credits per call in the second column.

| Tool | Credits | What it returns |
|------|---------|-----------------|
| `get_game_detail` | 0 | What happened in one NHL game? Returns both teams' full info, all betting odds (opening is the game-day morning line and first is each book's first posted line, so opening is usually later; odds_note says so when... |
| `get_schedule` | 0 | Which NHL games are coming up? Returns only unplayed future games for the next N days (default 7), each NHL game with line: the median across books of each book's latest pregame moneylines, puck line (home) and... |
| `get_season_file` | 0 | How do I get a whole season in one file? Use this for a CSV or Parquet file instead of paging through calls: games, plays, player game stats or injuries for a season. |
| `get_standings` | 0 | Where do NHL teams rank in their division or conference? Returns points, wins, losses, OT losses, regulation wins and regulation-plus-overtime wins (NHL, the first tiebreakers), each team's division rank, wildcard... |
| `get_data_status` | 1 | How fresh is the data? Check before you rely on it, or to say when something was last updated. |
| `list_teams` | 1 | What are the NHL team abbreviations? Returns team abbreviations, or all 32 active NHL teams with city, conference, division, and arena. |
| `get_injuries` | 2 | Which NHL players are injured, and when are they due back? Returns the NHL injury report (Out, Day-To-Day, Injured Reserve, Suspension) with the injury and expected return, as captured on the latest day or on date,... |
| `search_players` | 2 | What is an NHL player's id? Looks up a player by name. |
| `get_fantasy_points` | 5 | How many fantasy points did a player score each game? Returns a player's fantasy points game by game under a named scoring system (draftkings (DraftKings classic), fanduel (FanDuel)) or your own weights, with each... |
| `get_game_probabilities` | 5 | What does the market think of one game, apart from any one book's price? Returns the average implied probability (margin in) and the fair probability (margin out) for the moneyline, each puck line and each total,... |
| `get_games` | 5 | Which NHL games match these filters? Lists past or future games with filters. |
| `get_goalie_stats` | 5 | Which goalies rank highest? Ranks goalies and compares goalie performance. |
| `get_line_at_time` | 5 | What was a sportsbook's line at a given moment, compared with the close? Returns it. |
| `get_line_vs_close` | 5 | Where did a market open, where did it close, and how did the result compare with the close? Returns it. |
| `get_player_game_log` | 5 | How did a player do in each game? Returns a player's game-by-game stat lines for a season, not a season total. |
| `get_player_stats` | 5 | Who is this NHL player? Returns bio, team, and physical attributes. |
| `get_playoff_projections` | 5 | What are each NHL team's playoff chances? Returns each NHL team's chance to make the playoffs, win its division, win the Presidents' Trophy or take its conference's top seed, with projected points, from a season... |
| `get_predictions` | 5 | Who does our model favour in tonight's NHL games? Returns home and away win probability, the A/B/C confidence grade, start time, plus the model version and when the slate was generated. |
| `get_rest_and_travel` | 5 | What is a team's schedule context, with rest and travel? Returns days of rest before each game, whether it is a back-to-back (and a third game in 4 days or a fourth in 6), the home or away streak it extends, and the... |
| `get_skater_season_stats` | 5 | Which skaters rank highest? Ranks skaters and compares scoring. |
| `get_starting_goalies` | 5 | Who starts in goal tonight? Returns for each NHL game on a day (default today, US Eastern), both teams' starting goalie with name, NHL player_id, status (confirmed, expected, likely or unknown) and when the pick last... |
| `get_strength_of_schedule` | 5 | How hard is each team's schedule? Returns how hard each team's schedule is: the average rating of the opponents it has played and of those still to come, with home and away counts, the gap to a typical schedule and a... |
| `get_team_stats` | 5 | How is one NHL team doing? Returns record, goals for and against, league rank, and 5v5 possession (Corsi%, Fenwick%, expected goals for and against). |
| `get_alt_lines` | 10 | What are the alternate puck lines and totals for a game? Returns every point on each book's ladder with its price (e.g. |
| `get_fair_prices` | 10 | What is the no-margin (fair) price of a game's markets? Returns it: each book's prices with its margin taken out, the median fair probability across books with the lowest and highest book, and that median written as... |
| `get_head_to_head` | 10 | How have two NHL teams done against each other? Compares two teams' history. |
| `get_lines` | 10 | Which line combinations did a team use? Returns its forward lines and defence pairs at 5v5, power-play and penalty-kill units, ranked by seconds together over its last few games (default 3, up to 10), plus each... |
| `get_market_odds` | 10 | What did the extra betting markets for a game do over time? Returns the regulation result (three-way, a draw is possible), the 1st period result and puck line, and the 1st, 2nd and 3rd period totals. |
| `get_odds` | 10 | What are the betting lines for an NHL game? Pass game_id for one game (10 credits): moneyline, puck line and total by bookmaker, opening and closing. |
| `get_player_props` | 10 | What are the player prop lines for a game? Returns over/under on points, goals, assists, shots on goal, blocked shots, goalie saves, power-play points, anytime and first goal scorer, from May 2023. |
| `get_plays` | 10 | What happened on each play? Returns goals, shots, misses, blocks, faceoffs, hits, giveaways, takeaways, penalties, with rink coordinates, strength state (5v5, 5v4), zone, and the players involved. |
| `get_prop_history` | 10 | How did a player do against his prop line over time? Shows for one market (points, goals, assists, shots on goal, blocked shots, goalie saves, power-play points, or anytime or first goal scorer), one row per game... |
| `get_prop_movement` | 10 | How did a player's prop line move before a game? Shows how one player's prop line moved before a game: every capture we hold, book by book and oldest first, with the line, both prices and the minutes before the start. |
| `get_prop_probabilities` | 10 | What does the market think of the player props in one game? Returns it, apart from any one book's price: for each player and each line, the average implied probability (margin in) and the fair probability (margin... |
| `get_shifts` | 10 | Who was on the ice and when? Returns every player's shifts in one NHL game, each with period, start and end (period clock and seconds from the opening faceoff) and duration, plus the official boxscore time on ice and... |
| `get_shot_map` | 10 | Where were the shots taken from? Returns every shot attempt with rink coordinates, shot type, strength, shooter and goalie, and for the NHL our expected-goals value (xg) on each unblocked attempt. |
| `get_situation_time` | 10 | How long did each team spend at each strength? Returns the seconds each team spent at 5v5, 5v4, 4v5, 4v4, 6v5 with the goalie pulled and every other on-ice state in an NHL game, split into regulation and overtime,... |
| `get_book_accuracy` | 25 | Which sportsbooks priced games most accurately? Compares sportsbooks on how well their closing prices matched the result: for one market (moneyline, puck line, total) and up to 3 seasons, each book's Brier score and... |
| `get_line_movement` | 25 | How did NHL betting lines move over time? Returns time-series snapshots grouped by bookmaker. |
| `get_prop_backtest` | 25 | How often do kinds of player props go over or under? Test an idea about player props without pulling every row: how often a kind of prop went over or under against what the market implied, across every finished game... |
| `get_prop_correlation` | 25 | How often do two or three player props in the same game hit together? Shows pass legs [{player, market, side, line?}] (a player id or full name, a market, over or under, and optionally one line to test instead of... |
| `get_prop_projections` | 25 | Paid plans only (not available on the free plan). |

## Data Coverage

| Category | Details |
|----------|---------|
| **Games** | 23,000+ across 16 seasons |
| **Play-by-play** | Every event since 2010-11 with rink coordinates (6.9M+ events) |
| **Odds** | Every game from 2019-20: about 16 to 18 books a game from 2020-21 to 2023-24 and 8 since |
| **Line movement** | Hourly snapshots from September 2026 |
| **Players** | 4,800+ skaters and goalies |
| **Computed** | Expected goals, GSAX, Corsi and Fenwick |
| **PWHL** | Games, standings, play-by-play and shot locations; pass `league: "pwhl"` ([details](https://puckapi.com/pwhl?utm_source=github&utm_medium=readme&utm_campaign=puckapi-mcp)) |
| **Updates** | Games daily; odds captured hourly |

Live coverage by season: [historical odds](https://puckapi.com/data/historical-odds?utm_source=github&utm_medium=readme&utm_campaign=puckapi-mcp) · [play-by-play](https://puckapi.com/data/play-by-play?utm_source=github&utm_medium=readme&utm_campaign=puckapi-mcp) · [shot data](https://puckapi.com/data/shot-data?utm_source=github&utm_medium=readme&utm_campaign=puckapi-mcp)

---

## Pricing

| Plan | Credits/mo | Price |
|------|-----------|-------|
| **Free** | 500 every month | $0 |
| **Starter** | 10,000 | $19/mo |
| **Pro** | 30,000 | $49/mo |
| **Scale** | 125,000 | $149/mo |
| **Business** | 300,000 | $299/mo |

Tools cost 1 to 25 credits a call ([per-tool costs](https://puckapi.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=puckapi-mcp)). Wallet top-ups from $5 never expire.

---

## REST API

PuckAPI also offers a standard REST API:

```bash
curl -X POST https://mcp.puckapi.com/v1/get_standings \
  -H "x-api-key: YOUR_API_KEY"
```

Full documentation at [puckapi.com/docs](https://puckapi.com/docs?utm_source=github&utm_medium=readme&utm_campaign=puckapi-mcp).

---

## Used by

[PuckCast](https://puckcast.ai/), our NHL predictions site, runs on this API.

## Related

| | |
|---|---|
| **[SportsDataHQ skills](https://github.com/sports-data-hq/sportsdatahq-skills)** | 16 hockey skills in this repo, 89 across nine sports: previews, props research, goalie and xG reports, models |
| **[puckapi.com](https://puckapi.com?utm_source=github&utm_medium=readme&utm_campaign=puckapi-mcp)** | Sign up, dashboard, API docs |
| **[NHL odds tonight](https://puckapi.com/odds?utm_source=github&utm_medium=readme&utm_campaign=puckapi-mcp)** | Every tracked sportsbook's moneyline, puck line and total, refreshed hourly |
| **[NHL player props today](https://puckapi.com/props?utm_source=github&utm_medium=readme&utm_campaign=puckapi-mcp)** | Points, goals, shots, saves and anytime scorer: the consensus line and the best over and under price per player |
| **[Shots on goal prop history](https://puckapi.com/guides/nhl-shots-on-goal-prop-history-python?utm_source=github&utm_medium=readme&utm_campaign=puckapi-mcp)** | How often a player goes over his shots line, game by game, in Python |

### Other sports, same tools and key format

| | |
|---|---|
| **[EndzoneAPI](https://github.com/sports-data-hq/endzoneapi-mcp)** | NFL and college football |
| **[DunkAPI](https://github.com/sports-data-hq/dunkapi-mcp)** | NBA, WNBA and college basketball |
| **[FastballAPI](https://github.com/sports-data-hq/fastballapi-mcp)** | MLB and college baseball |
| **[StrikerAPI](https://github.com/sports-data-hq/strikerapi-mcp)** | Soccer, 17 competitions |
| **[AcesAPI](https://github.com/sports-data-hq/acesapi-mcp)** | ATP and WTA tennis |
| **[BirdieAPI](https://github.com/sports-data-hq/birdieapi-mcp)** | PGA Tour and other golf tours |
| **[FighterAPI](https://github.com/sports-data-hq/fighterapi-mcp)** | UFC, PFL and Bellator |

---

<div align="center">

**[puckapi.com](https://puckapi.com?utm_source=github&utm_medium=readme&utm_campaign=puckapi-mcp)** · **[API Docs](https://puckapi.com/docs?utm_source=github&utm_medium=readme&utm_campaign=puckapi-mcp)** · **[Skills](https://github.com/sports-data-hq/sportsdatahq-skills)**

<sub>MIT License</sub>

</div>
