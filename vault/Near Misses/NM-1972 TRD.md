---
near_miss: "NM-1972"
symbol: "TRD"
contract: "0x40E03054EB3caC0C77C3AF369BC10e2A4607de1b"
detected_at: "2026-12-18T20:23:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/57=1.65 (need >=2)"
margin_diff: -0.351
margin_diff_pct: -17.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.513
max_drawdown_pct: -5.812
chg_30m_pct: -5.812
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -7.677
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1972 TRD

Coin: [[TRD-40e0de1b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/57=1.65 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +135% (need +50..+300), 1h +618% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.61 (need >=0.82)
- [[Rule F3]] PASS: liq $26,905 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/57=1.65 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.9 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.513%, max drawdown -5.812%, 30m change -5.812%, first touch neither, hypothetical exit F6_TIME -7.677% → LOSS
