---
near_miss: "NM-4045"
symbol: "ROCK"
contract: "0x2Bec8690E5966a77920E110f024a2Af3d4caA237"
detected_at: "2026-12-23T21:10:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/69=1.30 (need >=2)"
margin_diff: -0.696
margin_diff_pct: -34.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.11
max_drawdown_pct: 0.0
chg_30m_pct: 20.11
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.731
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4045 ROCK

Coin: [[ROCK-2beca237]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/69=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $41,034 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/69=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.11%, max drawdown 0.0%, 30m change 20.11%, first touch neither, hypothetical exit TIME_30M 17.731% → WIN
