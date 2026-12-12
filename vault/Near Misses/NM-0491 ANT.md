---
near_miss: "NM-0491"
symbol: "ANT"
contract: "0xB2549270c30275E004aA2e951619eD9957b68619"
detected_at: "2026-12-12T14:32:41-05:00"
failed_check: "F1"
failed_detail: "5m +409% (need +50..+300), 1h +409% (need <= +3500)"
margin_diff: 109.0
margin_diff_pct: 36.33
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 24.59
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.449
hypothetical_outcome: null
smart_wallet_count: 28
tags: ["near-miss", "failed/F1", "tracking"]
---
# Near miss NM-0491 ANT

Coin: [[ANT-b2548619]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +409% (need +50..+300), 1h +409% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +409% (need +50..+300), 1h +409% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $21,514 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 57/28=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.98 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status tracking, max gain 24.59%, max drawdown 0.0%, 30m change None%, first touch TP, hypothetical exit TP 21.449% → tracking
