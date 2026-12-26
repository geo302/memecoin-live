---
near_miss: "NM-3346"
symbol: "Pilly"
contract: "0x00C11edE2A4D7C76C91a5a13198dd5e32Befad13"
detected_at: "2026-12-22T01:12:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/65=1.20 (need >=2)"
margin_diff: -0.8
margin_diff_pct: -40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -10.239
chg_30m_pct: -1.781
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.017
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3346 Pilly

Coin: [[Pilly-00c1ad13]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/65=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +227% (need +50..+300), 1h +227% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $39,728 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/65=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -10.239%, 30m change -1.781%, first touch SL, hypothetical exit STOP -12.017% → LOSS
