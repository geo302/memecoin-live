---
near_miss: "NM-4018"
symbol: "ANTSCI"
contract: "0xcCc8bc4cB437B43A465735dDdeb153F59f4B5b07"
detected_at: "2026-12-23T19:22:57-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.40 (need >=0.82)"
margin_diff: -0.417
margin_diff_pct: -50.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 324.841
max_drawdown_pct: 0.0
chg_30m_pct: 324.841
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.21
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4018 ANTSCI

Coin: [[ANTSCI-ccc85b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.40 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +76.35% (need +50..+300), 1h +105% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.40 (need >=0.82)
- [[Rule F3]] PASS: liq $28,728 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 77/36=2.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 324.841%, max drawdown 0.0%, 30m change 324.841%, first touch TP, hypothetical exit TP 24.21% → WIN
