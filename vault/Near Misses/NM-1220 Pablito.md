---
near_miss: "NM-1220"
symbol: "Pablito"
contract: "0x892D2f23d01d2c6786727608bbDF6Ab370E93Cd7"
detected_at: "2026-12-16T21:33:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/67=1.09 (need >=2)"
margin_diff: -0.91
margin_diff_pct: -45.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.101
max_drawdown_pct: 0.0
chg_30m_pct: 30.101
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.525
hypothetical_outcome: "WIN"
smart_wallet_count: 16
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1220 Pablito

Coin: [[Pablito-892d3cd7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/67=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $35,251 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/67=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.101%, max drawdown 0.0%, 30m change 30.101%, first touch TP, hypothetical exit TP 27.525% → WIN
