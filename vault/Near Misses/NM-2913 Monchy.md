---
near_miss: "NM-2913"
symbol: "Monchy"
contract: "0x5A3EBa2E4dcE23a9b22878631F0FBb72E60d77fE"
detected_at: "2026-12-20T19:14:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/64=1.11 (need >=2)"
margin_diff: -0.891
margin_diff_pct: -44.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.139
max_drawdown_pct: -3.085
chg_30m_pct: 7.139
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.017
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2913 Monchy

Coin: [[Monchy-5a3e77fe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/64=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $39,075 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/64=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.139%, max drawdown -3.085%, 30m change 7.139%, first touch neither, hypothetical exit F6_TIME 5.017% → WIN
