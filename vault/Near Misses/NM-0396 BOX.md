---
near_miss: "NM-0396"
symbol: "BOX"
contract: "0xD97aa2D0BcEe6a5461552E50bF5f1fd12a72B0C5"
detected_at: "2026-12-10T16:16:52-05:00"
failed_check: "F1"
failed_detail: "5m +564% (need +50..+300), 1h +564% (need <= +3500)"
margin_diff: 264.0
margin_diff_pct: 88.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 151.197
max_drawdown_pct: -14.672
chg_30m_pct: 59.526
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -1.288
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0396 BOX

Coin: [[BOX-d97ab0c5]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +564% (need +50..+300), 1h +564% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +564% (need +50..+300), 1h +564% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $36,046 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 202/51=3.96 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.78 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 151.197%, max drawdown -14.672%, 30m change 59.526%, first touch SL, hypothetical exit BREAKEVEN -1.288% → LOSS
