---
near_miss: "NM-2008"
symbol: "ALONe"
contract: "0xe0Ffa5091AC0C55Dda2D17422fD1802F92dB3a87"
detected_at: "2026-12-18T22:12:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 102/68=1.50 (need >=2)"
margin_diff: -0.5
margin_diff_pct: -25.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -4.47
chg_30m_pct: -4.47
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -6.362
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2008 ALONe

Coin: [[ALONe-e0ff3a87]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 102/68=1.50 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +270% (need +50..+300), 1h +634% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.37 (need >=0.82)
- [[Rule F3]] PASS: liq $27,466 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 102/68=1.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -4.47%, 30m change -4.47%, first touch neither, hypothetical exit F6_TIME -6.362% → LOSS
