---
near_miss: "NM-2905"
symbol: "GARY"
contract: "0x3AF6f3a62C351a81868a3b4C9367f8b963d3394f"
detected_at: "2026-12-20T18:43:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/59=1.22 (need >=2)"
margin_diff: -0.78
margin_diff_pct: -39.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.337
max_drawdown_pct: -5.907
chg_30m_pct: 36.337
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.637
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2905 GARY

Coin: [[GARY-3af6394f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/59=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +190% (need +50..+300), 1h +190% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $39,364 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/59=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.337%, max drawdown -5.907%, 30m change 36.337%, first touch TP, hypothetical exit TP 33.637% → WIN
