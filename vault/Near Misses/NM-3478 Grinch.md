---
near_miss: "NM-3478"
symbol: "Grinch"
contract: "0x4a378709a55Cd3868ef7C3Ad06d78c8Eea7e9633"
detected_at: "2026-12-22T08:29:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/65=1.23 (need >=2)"
margin_diff: -0.769
margin_diff_pct: -38.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.844
max_drawdown_pct: 0.0
chg_30m_pct: 33.413
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.055
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3478 Grinch

Coin: [[Grinch-4a379633]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/65=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +205% (need +50..+300), 1h +205% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $38,549 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/65=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 40.844%, max drawdown 0.0%, 30m change 33.413%, first touch TP, hypothetical exit TP 38.055% → WIN
