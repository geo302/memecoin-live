---
near_miss: "NM-1467"
symbol: "SUDOKU"
contract: "0x9A119bD20cAC919D50fC544245DCa3474D007105"
detected_at: "2026-12-17T13:32:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/56=1.66 (need >=2)"
margin_diff: -0.339
margin_diff_pct: -16.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.657
max_drawdown_pct: -2.72
chg_30m_pct: -2.72
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.647
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1467 SUDOKU

Coin: [[SUDOKU-9a117105]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/56=1.66 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +581% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.63 (need >=0.82)
- [[Rule F3]] PASS: liq $25,201 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/56=1.66 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.657%, max drawdown -2.72%, 30m change -2.72%, first touch neither, hypothetical exit F6_TIME -4.647% → LOSS
