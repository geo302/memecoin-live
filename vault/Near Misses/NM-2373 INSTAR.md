---
near_miss: "NM-2373"
symbol: "INSTAR"
contract: "0x36fCdd20419E63DA009F09AC41142c42225D72b7"
detected_at: "2026-12-19T15:43:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 127/84=1.51 (need >=2)"
margin_diff: -0.488
margin_diff_pct: -24.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -19.621
chg_30m_pct: -0.379
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -21.212
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2373 INSTAR

Coin: [[INSTAR-36fc72b7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 127/84=1.51 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +222% (need +50..+300), 1h +1030% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.86 (need >=0.82)
- [[Rule F3]] PASS: liq $33,820 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 127/84=1.51 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.88 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -19.621%, 30m change -0.379%, first touch SL, hypothetical exit STOP -21.212% → LOSS
