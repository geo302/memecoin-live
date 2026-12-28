---
near_miss: "NM-2187"
symbol: "WHOSRIGHT"
contract: "0x428fB7C53C102d2f2ff3163603757E4b7ca078F2"
detected_at: "2026-12-19T06:34:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/74=1.12 (need >=2)"
margin_diff: -0.878
margin_diff_pct: -43.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -10.299
chg_30m_pct: -7.725
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.076
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2187 WHOSRIGHT

Coin: [[WHOSRIGHT-428f78f2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/74=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $39,697 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/74=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -10.299%, 30m change -7.725%, first touch SL, hypothetical exit STOP -12.076% → LOSS
