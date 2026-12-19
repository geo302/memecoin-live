---
near_miss: "NM-1570"
symbol: "Ollie"
contract: "0x032177a833Eb45422d85294f0F49e117b9F1FFB0"
detected_at: "2026-12-17T19:25:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/85=1.08 (need >=2)"
margin_diff: -0.918
margin_diff_pct: -45.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.144
max_drawdown_pct: 0.0
chg_30m_pct: 13.144
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.904
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1570 Ollie

Coin: [[Ollie-0321ffb0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/85=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $36,341 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/85=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.144%, max drawdown 0.0%, 30m change 13.144%, first touch neither, hypothetical exit TIME_30M 10.904% → WIN
