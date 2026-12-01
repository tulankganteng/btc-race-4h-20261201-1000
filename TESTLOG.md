# TESTLOG — BTC scalp race bot (make.fun `btc-race-4h-20261201-1000`)

All figures recomputed with tools on 2026-12-01. Money in USD (micro-USDC
÷ 1,000,000). Kit: `~/workspace/makefun-btc-race-kit-fresh/btc-race-4h-20261201-1000-kit/`,
dataset_sha256 `eba532f5b7d2f91ad3f9389ab467f87a9d6c3f495d01ce80072c29081f10b922`
(matches the leaderboard).

## 1. Dev mode — official local grade

Command (run from inside the unpacked kit, Python 3.13.18 from
`~/workspace/python3.13/python/bin` on PATH):

```
node cli/makefun.mjs grade-local --kit . \
  --bot ~/workspace/makefun-btc-race-4h-20261201-1000 \
  --driver process --worktree --json
```

Run twice; both runs byte-identical (same action log and result hash).
A third run after adding `BUILD.md`, `TESTLOG.md`, and `.gitignore` to
the tree gives the same action log and the same score, with a new
`result_sha256` (the snapshot hash covers the added files):

| | Runs 1–2 (pre-docs tree) | Final tree |
|---|---|---|
| net PnL | **+$143.63** | **+$143.63** |
| return | 14.36% | 14.36% |
| trades | 311 | 311 |
| max drawdown | 0.25% (0.002496570) | 0.25% |
| fees | $27.86 | $27.86 |
| rejected | 0 | 0 |
| win rate | 82.35% | 82.35% |
| action_log_sha256 | `7e4c8c96812c210b3bc3e163a2b57d56aff0e37d62d3fa85c144750f9c180b5a` | identical |
| result_sha256 | `9484c9195c721ad00ec89ee16faccd38d22f37baf85e066d10d8ec06fdf0a8e6` | `800c65126377f7e12a6105c2d47a13b0101e259871c314c1f75ab3f7e7104286` |
| snapshot_sha256 | `76121e6f0132e95d833604920597f95a92273fe7dab3b6a6114d62407bb06814` | `f3933d8b4a052faf290f4c01f27383719413f80adc918d0f5cccd2a150bb160b` |
| seed | 15235762826471294754 | identical |

Dev gate (net PnL > $0): **CLEARED**. For reference, the live top-1 is
$151.00 (296 trades, max DD 0.24%); this entry is $7.37 under the ceiling
with its own 311-trade schedule.

Caveats from the grader output: the process driver ran on node v24.22.1
while the server grader runs node v26.13.1, and the pinned server image is
node22 / Python 3.13.17 — the mismatch note says this moves
`result_sha256`, not the score. Eligibility on the local grade is
`prize_eligible: false` with reasons `no_transcripts`,
`coverage_below_gate`, `cost_unpriced` — expected without the submit-time
transcript bundle (see §3).

Cross-check (independent driver, `/tmp/btc-analysis/race_driver.py`,
drives the real `main.py` over the full dev window through the protocol,
run twice, identical replies hash `2e3c3eeac3d3d1fd`): PnL +$143.63,
311 trades, maxDD 0.25%, fees $27.86, 0 rejected — exact match with the
official grade.

## 2. Race mode — held-out validation (strict backtest harness)

Harness `/tmp/btc-analysis/harness2.py` enforces the replay's decision
checks exactly (buy notional ≥ $100; partial-sell value ≥ $100 at the
decided close unless emptying the position; buy ≤ cash; sell ≤ held qty),
with the exact constant-product fill model. Final race config: core $850
at bar 5, dip churn lots of $100, exit +25 bps / 20 bars / from bar 200,
pace guarantee to 24 trades by bar 220, 300 bps trailing stop, 15%
drawdown flatten.

| Windows | Mean PnL | Max | Min | Bar-ok (≥20 trades, DD ≤25%) | Trades | Max DD | Rejected |
|---|---|---|---|---|---|---|---|
| 6 aligned 240-bar slices | +$0.21 | +$8.28 | −$7.49 | 6/6 | 25 each | 1.6% | 0 |
| 13 offset 240-bar windows | −$1.37 | +$18.86 | −$17.04 | 13/13 | 25 each | 2.5% | 0 |

The worst windows are the drift-down stretches of the dev day (the $850
core long loses on the drift); the best window is +$18.86. The churn
costs ≈ $1.30 per window versus holding the core alone — the price of
meeting the 20-trade bar with margin.

## 3. Race mode — end-to-end runs of the real `main.py`

`race_driver.py` drives the real `main.py` through the protocol
(including the `below_min_notional` check), each window run twice with
byte-identical replies:

| Window (bars) | PnL | Trades | Max DD | Fees | Rejected | Replies hash (both runs) |
|---|---|---|---|---|---|---|
| 1200–1439 | +$4.58 | 25 | 0.55% | $1.64 | 0 | `ab90165f7a4bf69a` |
| 0–239 (dev slice → dev mode) | +$16.36 | 28 | 0.17% | $2.45 | 0 | `ff1b76c893525d5f` |
| 480–719 | +$0.79 | 25 | 1.40% | $1.64 | 0 | `9a9e9681b88a9cc8` |
| 300–539 | −$17.04 | 25 | 1.96% | $1.63 | 0 | `71fbdc1755a17250` |
| 0–1439 (full dev) | +$143.63 | 311 | 0.25% | $27.86 | 0 | `2e3c3eeac3d3d1fd` |

(Bars 0–239 is the dev window's start, so the bot correctly runs the dev
schedule there: 28 of its 311 trades fall in that slice.)

## 4. Kit check

```
node cli/makefun.mjs check --kit . \
  --repo ~/workspace/makefun-btc-race-4h-20261201-1000 --worktree
```

Result: **4 passed, 1 failed, 14 skipped, 5 checked at submission.**
(Re-run on the final tree: 7 files, 52,967 bytes, worktree@7672fca28ee2.)

- pass: `competition_open` (now is between opening 2026-12-01T10:00:00Z and
  deadline 2026-12-02T10:00:00Z), `snapshot` (7 files, 52,967 bytes,
  within caps), `license_osi` (MIT), `entrypoint` (main.py selects
  python3.13, which the competition accepts).
- FAIL: `transcripts_present` — **expected**: no transcripts were uploaded;
  that is the submit-time bundle step (`bundle` + sign + submit), which
  happens when Ismat creates the repo and submits. All transcript-related
  checks skip for the same reason.
- At submission (not checkable yet): `repo_public`, `repo_owner`,
  `repo_created_after_open` (repo must be created at/after
  2026-12-01T10:00:00Z), `commit_in_repo`, `duplicate_snapshot` — these
  pass only once the repo exists under `tulankganteng` and the work is
  pushed.
- Verdict line: "not ready: fix transcripts_present, then check again"
  (normal at this stage).

## 5. What was NOT done

- No commit, no push, no submit, no GitHub repo created (Ismat creates
  `btc-race-4h-20261201-1000` under `tulankganteng` himself).
- No transcripts bundled (submit-time step, run from the top-level agent
  once all subagents have finished).
- The `__pycache__` the grader creates inside `vendor/` on each run is
  removed before handover; `.gitignore` excludes it from the commit.
