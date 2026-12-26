---
near_miss: "NM-4474"
symbol: "call"
contract: "0x7221Ae49c04C1d8d5404b4F15901C94fc64aB945"
detected_at: "2026-12-24T21:03:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/54=1.26 (need >=2)"
margin_diff: -0.741
margin_diff_pct: -37.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.293
max_drawdown_pct: -11.611
chg_30m_pct: 20.293
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.361
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4474 call

Coin: [[call-7221b945]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/54=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +224% (need +50..+300), 1h +224% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $42,461 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/54=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.293%, max drawdown -11.611%, 30m change 20.293%, first touch SL, hypothetical exit STOP -13.361% → LOSS
