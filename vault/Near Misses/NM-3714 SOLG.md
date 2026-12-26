---
near_miss: "NM-3714"
symbol: "SOLG"
contract: "0xbD34c23A37Ee68B79e28ad34Ee12869CD327e830"
detected_at: "2026-12-22T23:45:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/81=1.04 (need >=2)"
margin_diff: -0.963
margin_diff_pct: -48.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.679
max_drawdown_pct: 0.0
chg_30m_pct: 0.679
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.314
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3714 SOLG

Coin: [[SOLG-bd34e830]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/81=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $38,561 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/81=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.679%, max drawdown 0.0%, 30m change 0.679%, first touch neither, hypothetical exit F6_TIME -1.314% → LOSS
