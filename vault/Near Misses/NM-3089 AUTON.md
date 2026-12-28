---
near_miss: "NM-3089"
symbol: "AUTON"
contract: "0x46ce63bed4e0c952f27f838a53301053f985ec5b"
detected_at: "2026-12-21T08:49:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/53=1.13 (need >=2)"
margin_diff: -0.868
margin_diff_pct: -43.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.316
max_drawdown_pct: -18.963
chg_30m_pct: 24.316
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -20.567
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3089 AUTON

Coin: [[AUTON-46ceec5b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/53=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +144.11% (need +50..+300), 1h +144.11% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $32,282 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/53=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.316%, max drawdown -18.963%, 30m change 24.316%, first touch SL, hypothetical exit STOP -20.567% → LOSS
