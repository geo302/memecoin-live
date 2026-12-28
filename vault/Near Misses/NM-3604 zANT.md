---
near_miss: "NM-3604"
symbol: "zANT"
contract: "0x69e37eE8d2f6Bad7D80dA668Ae15D715cad20F50"
detected_at: "2026-12-22T17:06:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 57/49=1.16 (need >=2)"
margin_diff: -0.837
margin_diff_pct: -41.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.329
max_drawdown_pct: 0.0
chg_30m_pct: 53.329
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 43.557
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3604 zANT

Coin: [[zANT-69e30f50]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 57/49=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300), 1h +139% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $36,221 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 57/49=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 53.329%, max drawdown 0.0%, 30m change 53.329%, first touch TP, hypothetical exit TP 43.557% → WIN
