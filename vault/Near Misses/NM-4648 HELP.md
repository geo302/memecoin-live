---
near_miss: "NM-4648"
symbol: "HELP"
contract: "0x30839564F702B1BBdf43b9691EBCf663fDBD8317"
detected_at: "2026-12-25T07:34:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/75=1.17 (need >=2)"
margin_diff: -0.827
margin_diff_pct: -41.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.852
max_drawdown_pct: 0.0
chg_30m_pct: 4.852
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.776
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4648 HELP

Coin: [[HELP-30838317]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/75=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.21 (need >=0.82)
- [[Rule F3]] PASS: liq $40,475 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/75=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.852%, max drawdown 0.0%, 30m change 4.852%, first touch neither, hypothetical exit F6_TIME 2.776% → WIN
