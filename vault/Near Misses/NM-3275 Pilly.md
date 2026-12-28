---
near_miss: "NM-3275"
symbol: "Pilly"
contract: "0xF80FEF641268a2e4E16D087042194ba7311F8cF1"
detected_at: "2026-12-21T21:13:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/85=1.06 (need >=2)"
margin_diff: -0.941
margin_diff_pct: -47.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.563
max_drawdown_pct: 0.0
chg_30m_pct: 19.563
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.195
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3275 Pilly

Coin: [[Pilly-f80f8cf1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/85=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +194% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $38,380 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/85=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.563%, max drawdown 0.0%, 30m change 19.563%, first touch neither, hypothetical exit TIME_30M 17.195% → WIN
