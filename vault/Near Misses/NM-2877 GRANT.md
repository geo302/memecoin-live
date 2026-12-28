---
near_miss: "NM-2877"
symbol: "GRANT"
contract: "0x8AB9c76109BA802EBB217Cb72c692875d25858f7"
detected_at: "2026-12-20T17:23:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 156/128=1.22 (need >=2)"
margin_diff: -0.781
margin_diff_pct: -39.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.42
max_drawdown_pct: 0.0
chg_30m_pct: 8.42
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.273
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2877 GRANT

Coin: [[GRANT-8ab958f7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 156/128=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +910% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.90 (need >=0.82)
- [[Rule F3]] PASS: liq $31,784 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 156/128=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.42%, max drawdown 0.0%, 30m change 8.42%, first touch neither, hypothetical exit F6_TIME 6.273% → WIN
