---
near_miss: "NM-1072"
symbol: "BROK"
contract: "0xAa9c33431FcBb927E9BEf3C21846658A2b5318ef"
detected_at: "2026-12-16T09:45:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/91=0.95 (need >=2)"
margin_diff: -1.055
margin_diff_pct: -52.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.58
max_drawdown_pct: 0.0
chg_30m_pct: 12.58
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.351
hypothetical_outcome: "WIN"
smart_wallet_count: 31
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1072 BROK

Coin: [[BROK-aa9c18ef]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/91=0.95 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $31,740 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/91=0.95 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.58%, max drawdown 0.0%, 30m change 12.58%, first touch neither, hypothetical exit TIME_30M 10.351% → WIN
