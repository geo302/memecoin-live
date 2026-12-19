---
near_miss: "NM-1614"
symbol: "Snappy"
contract: "0x72Ded0C35d36357c2A73aa988491d84917fbBf04"
detected_at: "2026-12-17T22:56:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/73=1.11 (need >=2)"
margin_diff: -0.89
margin_diff_pct: -44.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.961
max_drawdown_pct: 0.0
chg_30m_pct: 32.961
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.73
hypothetical_outcome: "WIN"
smart_wallet_count: 35
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1614 Snappy

Coin: [[Snappy-72debf04]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/73=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +133% (need +50..+300), 1h +133% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $32,882 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/73=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.961%, max drawdown 0.0%, 30m change 32.961%, first touch TP, hypothetical exit TP 26.73% → WIN
