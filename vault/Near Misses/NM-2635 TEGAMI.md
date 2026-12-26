---
near_miss: "NM-2635"
symbol: "TEGAMI"
contract: "0xD2Ad2F78068720Da22d261eC46fF50F3D40756aE"
detected_at: "2026-12-20T05:34:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 116/93=1.25 (need >=2)"
margin_diff: -0.753
margin_diff_pct: -37.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -18.203
chg_30m_pct: -18.203
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -19.823
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2635 TEGAMI

Coin: [[TEGAMI-d2ad56ae]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 116/93=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +929% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.61 (need >=0.82)
- [[Rule F3]] PASS: liq $32,324 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 116/93=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -18.203%, 30m change -18.203%, first touch SL, hypothetical exit STOP -19.823% → LOSS
