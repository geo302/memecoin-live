---
near_miss: "NM-0477"
symbol: "BEAT"
contract: "0x3DCa4A62d397d08CA23B5125289706449c75E8DC"
detected_at: "2026-12-12T12:46:02-05:00"
failed_check: "F1"
failed_detail: "5m +460% (need +50..+300), 1h +460% (need <= +3500)"
margin_diff: 160.0
margin_diff_pct: 53.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.28
max_drawdown_pct: 0.0
chg_30m_pct: 12.28
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.057
hypothetical_outcome: "WIN"
smart_wallet_count: 20
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0477 BEAT

Coin: [[BEAT-3dcae8dc]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +460% (need +50..+300), 1h +460% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +460% (need +50..+300), 1h +460% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $22,499 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 57/28=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.28%, max drawdown 0.0%, 30m change 12.28%, first touch neither, hypothetical exit TIME_30M 10.057% → WIN
