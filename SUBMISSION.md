# Measure Twice | Otari Fight Night

## 1. Fight card

On the Mac, both teams used the same local Qwen2.5 3B model. The harness displayed **53.8% net repair vs. 51.2% for stock**. Measure Twice fixed **47 of 80** dirty cells versus **45 of 80**, with four clean cells broken in both runs. Both teams ran 100% locally at $0 in logged gateway cost. This is one documented run, not a result on the hidden judging seed.

### Mac harness output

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


## 2. Team

Measure Twice separates general repairs from a category check. The first pass uses five-row batches and proposes only supported corrections to dates, vendors, amounts and notes. The second pass audits categories only, using the kit's public vendor mapping. The referee limits that pass to category, so it cannot overwrite other repairs. Both passes reuse the same weights as stock. Category repairs were stronger (70% vs. 25%), while note repairs were weaker and six duplicates remained. This comparison does not measure the effect of either stage in isolation.

## 3. Feedback (the friction log)

**Where did setup or the fight slow you down or break?**

Docker Compose was installed, but Docker Desktop wasn’t running. The first setup also had to download the Otari image and the 1.9 GB Qwen model. Once those were ready, the fight ran through without any failed requests.

**What did you look for in Otari (dashboard, logs, config) and not find?**

I used Terminal and the fight card for this run. The card showed me how many requests ran locally and what they cost. I didn’t spend enough time in the Otari dashboard to say what was missing there.

**Would you put Otari in front of your own local models after this? Why or why not?**

I’d try it on one of my own workflows. I liked being able to verify that every request went to my local model and cost zero dollars. I’d want to see how much I use that visibility in day-to-day work before making it part of my regular setup.

## 4. Video

[Original screen recording, with Jonathan’s own voice (MP4, 2:51)](https://github.com/JonDevOps/measure-twice/releases/download/otari-demo/otari-vid-2.mp4)
