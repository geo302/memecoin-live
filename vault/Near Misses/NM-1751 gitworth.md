---
near_miss: "NM-1751"
symbol: "gitworth"
contract: "0x08fB7F970bE0Caccf26D3A397855b010748a0dD4"
detected_at: "2026-12-18T08:55:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/62=1.10 (need >=2)"
margin_diff: -0.903
margin_diff_pct: -45.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.174
max_drawdown_pct: 0.0
chg_30m_pct: 24.174
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.715
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1751 gitworth

Coin: [[gitworth-08fb0dd4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/62=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $35,274 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/62=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.174%, max drawdown 0.0%, 30m change 24.174%, first touch TP, hypothetical exit TP 21.715% → WIN
