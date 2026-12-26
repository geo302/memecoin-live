---
near_miss: "NM-2853"
symbol: "FROGBOY"
contract: "0x1583a14A0d3D5B621ab816Ae4c6f43bc7F846CD5"
detected_at: "2026-12-20T15:53:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/75=1.16 (need >=2)"
margin_diff: -0.84
margin_diff_pct: -42.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.936
max_drawdown_pct: 0.0
chg_30m_pct: 36.936
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 34.225
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2853 FROGBOY

Coin: [[FROGBOY-15836cd5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/75=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $40,108 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/75=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.936%, max drawdown 0.0%, 30m change 36.936%, first touch TP, hypothetical exit TP 34.225% → WIN
