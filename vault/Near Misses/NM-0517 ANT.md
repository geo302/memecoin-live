---
near_miss: "NM-0517"
symbol: "ANT"
contract: "0x5698bA6ff9f2f66Ba3D3007ed52c6BB05ceb1e38"
detected_at: "2026-12-12T18:23:01-05:00"
failed_check: "F1"
failed_detail: "5m +384% (need +50..+300), 1h +384% (need <= +3500)"
margin_diff: 84.0
margin_diff_pct: 28.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 41.587
max_drawdown_pct: 0.0
chg_30m_pct: 39.297
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.884
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0517 ANT

Coin: [[ANT-56981e38]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +384% (need +50..+300), 1h +384% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +384% (need +50..+300), 1h +384% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $20,781 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 55/27=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 41.587%, max drawdown 0.0%, 30m change 39.297%, first touch TP, hypothetical exit TP 18.884% → WIN
