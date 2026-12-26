---
near_miss: "NM-2580"
symbol: "INSTAR"
contract: "0xdfC9C9e93A6c4b84FC9974Cf67Ab8D1c676dD1F0"
detected_at: "2026-12-20T02:36:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 143/108=1.32 (need >=2)"
margin_diff: -0.676
margin_diff_pct: -33.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.773
max_drawdown_pct: 0.0
chg_30m_pct: 4.773
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.699
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2580 INSTAR

Coin: [[INSTAR-dfc9d1f0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 143/108=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +231% (need +50..+300), 1h +917% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.68 (need >=0.82)
- [[Rule F3]] PASS: liq $32,002 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 143/108=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.773%, max drawdown 0.0%, 30m change 4.773%, first touch neither, hypothetical exit F6_TIME 2.699% → WIN
