---
near_miss: "NM-0961"
symbol: "Achi"
contract: "0xdA85112523c3b6d8E974c7113B6B4999dBEcc82A"
detected_at: "2026-12-16T00:43:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/78=1.13 (need >=2)"
margin_diff: -0.872
margin_diff_pct: -43.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.292
max_drawdown_pct: 0.0
chg_30m_pct: 18.292
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.95
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0961 Achi

Coin: [[Achi-da85c82a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/78=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +212% (need +50..+300), 1h +212% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $37,420 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/78=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.292%, max drawdown 0.0%, 30m change 18.292%, first touch neither, hypothetical exit TIME_30M 15.95% → WIN
