---
near_miss: "NM-2363"
symbol: "INSTAR"
contract: "0x6bf9a053564fC8d56A7198AE9E6C63382ee33fb5"
detected_at: "2026-12-19T15:15:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 127/87=1.46 (need >=2)"
margin_diff: -0.54
margin_diff_pct: -27.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.014
max_drawdown_pct: 0.0
chg_30m_pct: 3.014
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.974
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2363 INSTAR

Coin: [[INSTAR-6bf93fb5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 127/87=1.46 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +127% (need +50..+300), 1h +1021% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.76 (need >=0.82)
- [[Rule F3]] PASS: liq $33,587 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 127/87=1.46 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.014%, max drawdown 0.0%, 30m change 3.014%, first touch neither, hypothetical exit F6_TIME 0.974% → WIN
