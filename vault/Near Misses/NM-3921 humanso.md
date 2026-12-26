---
near_miss: "NM-3921"
symbol: "humanso"
contract: "0xb4E3EB527Bc0d00BFfabAC843E244fC845bd0162"
detected_at: "2026-12-23T12:59:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/51=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.698
max_drawdown_pct: 0.0
chg_30m_pct: 36.698
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.991
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3921 humanso

Coin: [[humanso-b4e30162]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/51=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +144% (need +50..+300), 1h +144% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $35,512 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/51=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.61 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.698%, max drawdown 0.0%, 30m change 36.698%, first touch TP, hypothetical exit TP 33.991% → WIN
