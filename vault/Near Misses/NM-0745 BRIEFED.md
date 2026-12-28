---
near_miss: "NM-0745"
symbol: "BRIEFED"
contract: "0x64bD6DBeD49ae00B5Be481C88f44A25AaB54d82B"
detected_at: "2026-12-15T06:54:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 98/83=1.18 (need >=2)"
margin_diff: -0.819
margin_diff_pct: -40.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.841
max_drawdown_pct: -6.532
chg_30m_pct: -6.532
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -8.383
hypothetical_outcome: "LOSS"
smart_wallet_count: 41
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0745 BRIEFED

Coin: [[BRIEFED-64bdd82b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 98/83=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +223% (need +50..+300), 1h +223% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $37,456 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 98/83=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.841%, max drawdown -6.532%, 30m change -6.532%, first touch neither, hypothetical exit F6_TIME -8.383% → LOSS
