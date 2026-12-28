---
near_miss: "NM-0940"
symbol: "Achi"
contract: "0xf75CEC98c74F233854aa7D573353De73B4D66C3c"
detected_at: "2026-12-15T22:59:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/67=1.19 (need >=2)"
margin_diff: -0.806
margin_diff_pct: -40.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.666
max_drawdown_pct: 0.0
chg_30m_pct: 7.317
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.192
hypothetical_outcome: "WIN"
smart_wallet_count: 42
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0940 Achi

Coin: [[Achi-f75c6c3c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/67=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +172% (need +50..+300), 1h +172% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $34,799 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/67=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.666%, max drawdown 0.0%, 30m change 7.317%, first touch neither, hypothetical exit F6_TIME 5.192% → WIN
