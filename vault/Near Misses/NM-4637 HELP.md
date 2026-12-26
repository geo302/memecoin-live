---
near_miss: "NM-4637"
symbol: "HELP"
contract: "0x56bb473d28457D20b0477392B373547566B6Aa32"
detected_at: "2026-12-25T07:04:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/90=1.01 (need >=2)"
margin_diff: -0.989
margin_diff_pct: -49.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.044
chg_30m_pct: -3.044
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.964
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4637 HELP

Coin: [[HELP-56bbaa32]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/90=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +221% (need +50..+300), 1h +221% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $43,325 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/90=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.044%, 30m change -3.044%, first touch neither, hypothetical exit F6_TIME -4.964% → LOSS
