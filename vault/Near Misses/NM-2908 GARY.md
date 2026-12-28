---
near_miss: "NM-2908"
symbol: "GARY"
contract: "0x4624C239fA7a56648d9C198A2f2A99e0AB0b914f"
detected_at: "2026-12-20T18:54:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/77=1.19 (need >=2)"
margin_diff: -0.805
margin_diff_pct: -40.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.036
max_drawdown_pct: 0.0
chg_30m_pct: 11.036
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.837
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2908 GARY

Coin: [[GARY-4624914f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/77=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +206% (need +50..+300), 1h +206% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $40,485 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/77=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.036%, max drawdown 0.0%, 30m change 11.036%, first touch neither, hypothetical exit F6_TIME 8.837% → WIN
