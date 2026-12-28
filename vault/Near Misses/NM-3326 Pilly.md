---
near_miss: "NM-3326"
symbol: "Pilly"
contract: "0x16daE87D2c028Ce04FBEA1A23a0ff4Bc45409bd5"
detected_at: "2026-12-21T23:44:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/62=1.16 (need >=2)"
margin_diff: -0.839
margin_diff_pct: -41.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.129
max_drawdown_pct: 0.0
chg_30m_pct: 21.278
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.592
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3326 Pilly

Coin: [[Pilly-16da9bd5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/62=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +170% (need +50..+300), 1h +170% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $36,954 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/62=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.129%, max drawdown 0.0%, 30m change 21.278%, first touch TP, hypothetical exit TP 25.592% → WIN
