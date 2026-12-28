---
near_miss: "NM-1641"
symbol: "NETWORK"
contract: "0x13Db63C53998B534DE0026584525DaB04da1D69a"
detected_at: "2026-12-18T01:06:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/77=1.06 (need >=2)"
margin_diff: -0.935
margin_diff_pct: -46.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.278
max_drawdown_pct: -7.188
chg_30m_pct: 4.278
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.213
hypothetical_outcome: "WIN"
smart_wallet_count: 35
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1641 NETWORK

Coin: [[NETWORK-13dbd69a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/77=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +225% (need +50..+300), 1h +225% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $38,861 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/77=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.278%, max drawdown -7.188%, 30m change 4.278%, first touch neither, hypothetical exit F6_TIME 2.213% → WIN
