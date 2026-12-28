---
near_miss: "NM-0576"
symbol: "Tuzki"
contract: "0x49dC058b1041314d9De74E5409e436E636C59591"
detected_at: "2026-12-13T03:36:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/44=1.86 (need >=2)"
margin_diff: -0.136
margin_diff_pct: -6.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.437
max_drawdown_pct: -4.78
chg_30m_pct: -4.78
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -6.665
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0576 Tuzki

Coin: [[Tuzki-49dc9591]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/44=1.86 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +580% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.50 (need >=0.82)
- [[Rule F3]] PASS: liq $25,222 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/44=1.86 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.437%, max drawdown -4.78%, 30m change -4.78%, first touch neither, hypothetical exit F6_TIME -6.665% → LOSS
