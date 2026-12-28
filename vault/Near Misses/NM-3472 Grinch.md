---
near_miss: "NM-3472"
symbol: "Grinch"
contract: "0x0EA0287c2e0057fbf4e940Fe4B30910Cb36C5C67"
detected_at: "2026-12-22T08:07:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/61=1.26 (need >=2)"
margin_diff: -0.738
margin_diff_pct: -36.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.022
max_drawdown_pct: 0.0
chg_30m_pct: 9.022
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.863
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3472 Grinch

Coin: [[Grinch-0ea05c67]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/61=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $37,376 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/61=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.022%, max drawdown 0.0%, 30m change 9.022%, first touch neither, hypothetical exit F6_TIME 6.863% → WIN
