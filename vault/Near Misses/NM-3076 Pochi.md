---
near_miss: "NM-3076"
symbol: "Pochi"
contract: "0x3247d93A223D4e4Ef5F5Ca50348E1E4ec72cba26"
detected_at: "2026-12-21T07:44:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/64=1.22 (need >=2)"
margin_diff: -0.781
margin_diff_pct: -39.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.614
max_drawdown_pct: 0.0
chg_30m_pct: 7.229
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.106
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3076 Pochi

Coin: [[Pochi-3247ba26]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/64=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +211% (need +50..+300), 1h +211% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $39,559 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/64=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.614%, max drawdown 0.0%, 30m change 7.229%, first touch neither, hypothetical exit F6_TIME 5.106% → WIN
