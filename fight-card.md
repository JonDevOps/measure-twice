# Fight card: Otari Fight Night

**measure-twice** beat the stock team by **+2.6 points**: net repair 53.8% vs 51.2% on 50 rows (58 messy, 80 problems), preset `medium`. Generated 2026-11-27T06:43:09+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: macOS 15.7.9 (arm64)
- CPU: Apple M1 Pro
- RAM: 16 GB
- GPU: Apple M1 Pro (unified memory)
- Ollama 0.40.17, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 51.2% | **53.8%** (+2.6) |
| Problems fixed | 45 / 80 | 47 / 80 |
| Clean cells broken | 4 | 4 |
| Cells exactly right (reference) | 84.4% | 79.2% |
| Duplicates kept | 0 | 6 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 3 | 0 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 47 | 2 |
| Request seconds (including failures) | 162.4 | 166.6 |
| Requests | 12 | 18 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 26.5 | 27.9 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 87.0%, vendor 26.3%, amount 92.3%, category 25.0%, note 60.0%

Repair rate per column, yours: date 69.6%, vendor 42.1%, amount 61.5%, category 70.0%, note 20.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 18 |
| Errors | 0 | 0 |
| Prompt tokens | 17511 | 16184 |
| Completion tokens | 6678 | 6573 |
| Avg gateway latency (ms) | 13490 | 9198 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| repair-with-evidence | qwen2.5:3b | 12 | 58 | 82.9 | 0 | 0 |
| category-audit | qwen2.5:3b | 6 | 56 | 83.6 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| repair-with-evidence | 10698 | 3261 | 61.3% | 49.8% | ollama: 12 |
| category-audit | 5486 | 3312 | 38.7% | 50.2% | ollama: 6 |

Most request time: **category-audit** (50.2%). Most tokens: **repair-with-evidence** (61.3%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 4045
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=720161 PRESET=medium ROWS=50 make fight`. Messy file sha256 `35a4a0661e33`. Team file sha256 `929237b60a07`, stock `13571dac3037`.
