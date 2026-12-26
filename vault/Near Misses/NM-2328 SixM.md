---
near_miss: "NM-2328"
symbol: "SixM"
contract: "0x4921899bdfB711a6e7ce548a2D4dE0842D531132"
detected_at: "2026-12-19T13:24:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 154/118=1.31 (need >=2)"
margin_diff: -0.695
margin_diff_pct: -34.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.849
max_drawdown_pct: 0.0
chg_30m_pct: 14.925
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.65
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2328 SixM

Coin: [[SixM-49211132]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 154/118=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +143% (need +50..+300), 1h +767% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.18 (need >=0.82)
- [[Rule F3]] PASS: liq $29,439 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 154/118=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.79 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.849%, max drawdown 0.0%, 30m change 14.925%, first touch neither, hypothetical exit TIME_30M 12.65% → WIN
