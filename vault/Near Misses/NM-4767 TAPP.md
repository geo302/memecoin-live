---
near_miss: "NM-4767"
symbol: "TAPP"
contract: "0xf3B6F3546f338758491b3b87489Cbeb19987F1Db"
detected_at: "2026-12-25T15:55:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/50=1.32 (need >=2)"
margin_diff: -0.68
margin_diff_pct: -34.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.699
max_drawdown_pct: -12.018
chg_30m_pct: 38.699
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.76
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4767 TAPP

Coin: [[TAPP-f3b6f1db]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/50=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +207% (need +50..+300), 1h +207% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $41,447 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/50=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 38.699%, max drawdown -12.018%, 30m change 38.699%, first touch SL, hypothetical exit STOP -13.76% → LOSS
