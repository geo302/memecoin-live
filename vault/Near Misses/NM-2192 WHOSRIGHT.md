---
near_miss: "NM-2192"
symbol: "WHOSRIGHT"
contract: "0xF816d652A89E8Dac11601F256AB894fC25ebc25e"
detected_at: "2026-12-19T06:51:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/63=1.22 (need >=2)"
margin_diff: -0.778
margin_diff_pct: -38.9
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: null
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: null
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "tracking"]
---
# Near miss NM-2192 WHOSRIGHT

Coin: [[WHOSRIGHT-f816c25e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/63=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +173% (need +50..+300), 1h +173% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $38,937 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/63=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status tracking, max gain 0.0%, max drawdown 0.0%, 30m change None%, first touch None, hypothetical exit F6_TIME -1.98% → tracking
