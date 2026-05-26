# NRL Betting Agent — 2026

Automated NRL match predictions, results tracking, and bet slip archive for the 2026 season.

## Weekly schedule

| When | What |
|---|---|
| Wednesday 7pm (Dublin) | 24-man squads absorbed, predictions generated, bet slip posted to `#nrl` Slack |
| Monday 9am (Dublin) | Round results scraped, bet outcomes tracked, digest posted to `#nrl` Slack |

## Structure

```
predictions/   Weekly prediction files — YYYY-MM-DD-round-N.md
results/       Post-round results and bet outcome tracking — YYYY-MM-DD-round-N.md
data/          ELO ratings, historical form, season data (populated by local agent)
```

## How predictions work

The Wednesday routine scrapes NRL 24-man squads (announced Wednesday AEST), researches injury
and availability news, and generates predictions with confidence levels. Only bets >=58% are suggested.
Halfback/hooker availability is weighted most heavily.

Predictions cross-check against the local ELO + Monte Carlo + Kelly staking model.

## Local agent

Full betting model runs on local machine. See the local `nrl-betting-agent/` project for CLI commands.

## Season

2026 NRL Telstra Premiership
