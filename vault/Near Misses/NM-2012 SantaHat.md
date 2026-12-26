---
near_miss: "NM-2012"
symbol: "SantaHat"
contract: "0x44cAB529bA083498b246c980a65711a6519fC850"
detected_at: "2026-12-18T22:30:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/78=1.03 (need >=2)"
margin_diff: -0.974
margin_diff_pct: -48.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.364
max_drawdown_pct: 0.0
chg_30m_pct: 36.364
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.663
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2012 SantaHat

Coin: [[SantaHat-44cac850]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/78=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +146% (need +50..+300), 1h +146% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $36,738 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/78=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.364%, max drawdown 0.0%, 30m change 36.364%, first touch TP, hypothetical exit TP 33.663% → WIN
