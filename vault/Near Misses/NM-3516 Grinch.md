---
near_miss: "NM-3516"
symbol: "Grinch"
contract: "0x16fdd2F44155A997F6a6DD7A0ec497cE763a5AcB"
detected_at: "2026-12-22T11:00:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 100/82=1.22 (need >=2)"
margin_diff: -0.78
margin_diff_pct: -39.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.204
max_drawdown_pct: 0.0
chg_30m_pct: 10.204
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.022
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3516 Grinch

Coin: [[Grinch-16fd5acb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 100/82=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +236% (need +50..+300), 1h +236% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $40,657 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 100/82=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.204%, max drawdown 0.0%, 30m change 10.204%, first touch neither, hypothetical exit F6_TIME 8.022% → WIN
