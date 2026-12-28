---
near_miss: "NM-1062"
symbol: "AgenC"
contract: "0xe52d49586db7B596977b9b628AFa823872AaCbd5"
detected_at: "2026-12-16T08:56:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/74=1.05 (need >=2)"
margin_diff: -0.946
margin_diff_pct: -47.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.174
max_drawdown_pct: -2.823
chg_30m_pct: -2.823
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.747
hypothetical_outcome: "LOSS"
smart_wallet_count: 18
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1062 AgenC

Coin: [[AgenC-e52dcbd5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/74=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $34,173 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/74=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.174%, max drawdown -2.823%, 30m change -2.823%, first touch neither, hypothetical exit F6_TIME -4.747% → LOSS
