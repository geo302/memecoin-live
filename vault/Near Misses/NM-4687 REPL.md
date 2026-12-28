---
near_miss: "NM-4687"
symbol: "REPL"
contract: "0x644d011a106D99ea7868BC7eCE936AF081BF506e"
detected_at: "2026-12-25T09:59:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/54=1.20 (need >=2)"
margin_diff: -0.796
margin_diff_pct: -39.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.526
max_drawdown_pct: -16.658
chg_30m_pct: 17.526
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -18.308
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4687 REPL

Coin: [[REPL-644d506e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/54=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +210% (need +50..+300), 1h +210% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $41,787 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/54=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.526%, max drawdown -16.658%, 30m change 17.526%, first touch SL, hypothetical exit STOP -18.308% → LOSS
