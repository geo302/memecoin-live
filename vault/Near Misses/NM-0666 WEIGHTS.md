---
near_miss: "NM-0666"
symbol: "WEIGHTS"
contract: "0x92EcD0Fa8ee19Bb7F8fc93a99498c3EBE716794a"
detected_at: "2026-12-13T23:03:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/46=1.85 (need >=2)"
margin_diff: -0.152
margin_diff_pct: -7.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.35
max_drawdown_pct: 0.0
chg_30m_pct: 0.27
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.716
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0666 WEIGHTS

Coin: [[WEIGHTS-92ec794a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/46=1.85 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +204% (need +50..+300), 1h +615% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.37 (need >=0.82)
- [[Rule F3]] PASS: liq $25,595 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/46=1.85 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.35%, max drawdown 0.0%, 30m change 0.27%, first touch neither, hypothetical exit F6_TIME -1.716% → LOSS
