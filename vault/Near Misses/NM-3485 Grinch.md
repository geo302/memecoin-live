---
near_miss: "NM-3485"
symbol: "Grinch"
contract: "0xB3D6C40Ab8a5e8c04d81A3976C2D7eF3caB8ae29"
detected_at: "2026-12-22T08:46:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/54=1.13 (need >=2)"
margin_diff: -0.87
margin_diff_pct: -43.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.268
max_drawdown_pct: 0.0
chg_30m_pct: 18.268
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.926
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3485 Grinch

Coin: [[Grinch-b3d6ae29]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/54=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $34,794 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/54=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.268%, max drawdown 0.0%, 30m change 18.268%, first touch neither, hypothetical exit TIME_30M 15.926% → WIN
