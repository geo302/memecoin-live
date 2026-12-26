---
near_miss: "NM-4720"
symbol: "TAPP"
contract: "0x3b1d94d532F68c509a0b65BBA9Ea9976d06E2d7B"
detected_at: "2026-12-25T12:07:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/57=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -17.056
chg_30m_pct: -17.056
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.835
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4720 TAPP

Coin: [[TAPP-3b1d2d7b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/57=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +211% (need +50..+300), 1h +211% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $41,784 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/57=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -17.056%, 30m change -17.056%, first touch SL, hypothetical exit STOP -16.835% → LOSS
