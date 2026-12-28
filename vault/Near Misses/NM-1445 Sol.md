---
near_miss: "NM-1445"
symbol: "Sol"
contract: "0x9D070bE23918F9D4d9BF1CE34599F5fbFeABF54e"
detected_at: "2026-12-17T12:20:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/70=1.10 (need >=2)"
margin_diff: -0.9
margin_diff_pct: -45.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.524
max_drawdown_pct: 0.0
chg_30m_pct: 6.992
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.874
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1445 Sol

Coin: [[Sol-9d07f54e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/70=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +195% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $38,651 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/70=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.524%, max drawdown 0.0%, 30m change 6.992%, first touch neither, hypothetical exit F6_TIME 4.874% → WIN
