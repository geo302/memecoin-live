---
near_miss: "NM-2573"
symbol: "INSTAR"
contract: "0x527A21cd6840C93A80399c29777989164f1193Ac"
detected_at: "2026-12-20T02:20:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/81=1.09 (need >=2)"
margin_diff: -0.914
margin_diff_pct: -45.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -10.846
chg_30m_pct: -10.846
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.611
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2573 INSTAR

Coin: [[INSTAR-527a93ac]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/81=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +261% (need +50..+300), 1h +261% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $44,110 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/81=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -10.846%, 30m change -10.846%, first touch SL, hypothetical exit STOP -12.611% → LOSS
