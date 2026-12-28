---
near_miss: "NM-0349"
symbol: "KALOS"
contract: "0x3f68FA1Eb6F5AEefFE3884952487EF61bfB92b07"
detected_at: "2026-12-09T19:30:25-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.56 (need >=0.82)"
margin_diff: -0.258
margin_diff_pct: -31.46
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 57.476
max_drawdown_pct: -17.113
chg_30m_pct: 10.112
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.351
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0349 KALOS

Coin: [[KALOS-3f682b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.56 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +98.51% (need +50..+300), 1h +131% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.56 (need >=0.82)
- [[Rule F3]] PASS: liq $30,652 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 73/35=2.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.73 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 57.476%, max drawdown -17.113%, 30m change 10.112%, first touch TP, hypothetical exit TP 23.351% → WIN
