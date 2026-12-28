---
near_miss: "NM-3402"
symbol: "RYOSHI"
contract: "0xBf112250754EcF31aC8221ee77D30Fa2b1c5E37D"
detected_at: "2026-12-22T04:20:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/57=1.16 (need >=2)"
margin_diff: -0.842
margin_diff_pct: -42.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 57.009
max_drawdown_pct: 0.0
chg_30m_pct: 57.009
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 46.239
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3402 RYOSHI

Coin: [[RYOSHI-bf11e37d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/57=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +112% (need +50..+300), 1h +112% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $32,348 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/57=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 57.009%, max drawdown 0.0%, 30m change 57.009%, first touch TP, hypothetical exit TP 46.239% → WIN
