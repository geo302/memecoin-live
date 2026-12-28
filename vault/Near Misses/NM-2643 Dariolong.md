---
near_miss: "NM-2643"
symbol: "Dariolong"
contract: "0xE636b7ae5d4C37DA1F15820459aeD1ACED0E84f9"
detected_at: "2026-12-20T06:04:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/72=1.07 (need >=2)"
margin_diff: -0.931
margin_diff_pct: -46.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.339
max_drawdown_pct: 0.0
chg_30m_pct: 5.339
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.253
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2643 Dariolong

Coin: [[Dariolong-e63684f9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/72=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +210% (need +50..+300), 1h +210% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $40,919 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/72=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.339%, max drawdown 0.0%, 30m change 5.339%, first touch neither, hypothetical exit F6_TIME 3.253% → WIN
