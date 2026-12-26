---
near_miss: "NM-3616"
symbol: "KISHU"
contract: "0xFe1dFf716D8885b6069Bb63E920A4C3d39068D0e"
detected_at: "2026-12-22T17:40:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/80=1.01 (need >=2)"
margin_diff: -0.988
margin_diff_pct: -49.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.643
max_drawdown_pct: 0.0
chg_30m_pct: 10.643
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.452
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3616 KISHU

Coin: [[KISHU-fe1d8d0e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/80=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $39,379 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/80=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.643%, max drawdown 0.0%, 30m change 10.643%, first touch neither, hypothetical exit F6_TIME 8.452% → WIN
