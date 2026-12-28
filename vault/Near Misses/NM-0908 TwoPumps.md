---
near_miss: "NM-0908"
symbol: "TwoPumps"
contract: "0xA75EEAA0Ff142FC12ca462701Fdf732F86f5Bd4b"
detected_at: "2026-12-15T20:32:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/69=1.12 (need >=2)"
margin_diff: -0.884
margin_diff_pct: -44.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.415
max_drawdown_pct: -4.188
chg_30m_pct: -4.188
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -6.085
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0908 TwoPumps

Coin: [[TwoPumps-a75ebd4b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/69=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $35,982 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/69=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.415%, max drawdown -4.188%, 30m change -4.188%, first touch neither, hypothetical exit F6_TIME -6.085% → LOSS
