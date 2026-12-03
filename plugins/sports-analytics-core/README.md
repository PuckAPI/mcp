# SportsDataHQ: analytics core

Independent: SportsDataHQ and its sport brands (PuckAPI, DunkAPI, EndzoneAPI, FastballAPI, StrikerAPI, AcesAPI, BirdieAPI, FighterAPI, YorkerAPI) are not affiliated with or endorsed by the NHL, NBA, NFL, MLB, the NCAA or any other league, team or governing body. League and team names describe the data only.

Sport-agnostic skills: model building, feature engineering, backtesting, walk-forward validation, calibration, Elo, visualization, data pipelines, and comparing a model with the market as information. Charts from the visualization skill carry a small "Built with SportsDataHQ Skills" footer unless you ask to leave it off.

## Skills

- `backtesting`: Use when the user asks whether a sports model or system would have worked in the past, or how to split seasons to test it, for any sport, in plain wording.
- `data-pipeline`: Use when the user wants to automate a sports model or the numbers from a data pull do not line up. Holds the data checks other skills point to.
- `elo-engineering`: Use when the user asks to build Elo ratings, rate teams or players, tune K-factor or home advantage, carry ratings across seasons, add margin-of-victory, or mentions Fading, Form or Component Elo.
- `feature-engineering`: Use when the user asks to prepare data for a model, build rolling averages or recent-form features, add rest days or back-to-back flags, adjust for strength of schedule, build starter or goalkeeper quality features, use Elo as an input, or check features for leakage.
- `market-vs-model`: Use when the user puts a model's number next to the betting market, or asks what a price means as a probability, for any sport, in plain wording.
- `model-building`: Use when the user wants to build or choose a model that predicts sports outcomes, for any sport, in plain wording.
- `prediction-tracker`: Use when the user wants to log model predictions and grade them as games finish, for any sport, in plain wording.
- `probability-calibration`: Use when the user asks about the quality of a model's probabilities, for any sport, in plain wording.
- `season-pack-offline`: Use when no SportsDataHQ MCP tools are available in this session (no get_standings, get_leaders or similar tools listed) and the user asks about a sport's last completed season, or says they have no key or want to try before signing up.
- `visualization`: Use when the user wants a chart, plot, graph, picture or shareable image of an analysis, for example 'plot the calibration', 'make a matchup card', 'chart the model against the market', 'visualize that', 'make this look good for a post'.

## Data it sends

These skills hold methods only (modelling, validation, metrics). They make no calls of their own; the numbers come from whichever SportsDataHQ sport plugin you also install.

Promotion: `season-pack-offline` mentions the free API key at the sport's site when a question needs data the offline season pack does not hold, and tells you the pack licence asks for a credit line ("Data: <API name> (<site>)") if you publish work built on it. `visualization` adds a small "Built with SportsDataHQ Skills" footer to the charts it makes (bottom right) and says so; ask it to leave the footer off and it will.

Privacy policy: https://app.sportsdatahq.com/privacy

## Install

```
/plugin marketplace add sports-data-hq/sportsdatahq-skills
/plugin install sports-analytics-core@sportsdatahq
```

More: https://sportsdatahq.com/#skills. Licence: MIT (see LICENSE).
