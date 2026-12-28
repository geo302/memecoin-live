---
near_miss: "NM-3950"
symbol: "Ollie"
contract: "0x6295B32f76F76B9751DEA8119D1461BE16bF6B23"
detected_at: "2026-12-23T15:02:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/50=1.38 (need >=2)"
margin_diff: -0.62
margin_diff_pct: -31.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -16.329
chg_30m_pct: -4.68
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.986
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3950 Ollie

Coin: [[Ollie-62956b23]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/50=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +238% (need +50..+300), 1h +238% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $41,900 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/50=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -16.329%, 30m change -4.68%, first touch SL, hypothetical exit STOP -17.986% → LOSS
