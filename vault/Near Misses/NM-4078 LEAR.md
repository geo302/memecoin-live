---
near_miss: "NM-4078"
symbol: "LEAR"
contract: "0x6F6e5F955412767924C0344cAFEaa09555B71544"
detected_at: "2026-12-23T22:59:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/49=1.24 (need >=2)"
margin_diff: -0.755
margin_diff_pct: -37.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.394
max_drawdown_pct: -13.244
chg_30m_pct: 16.394
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.962
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4078 LEAR

Coin: [[LEAR-6f6e1544]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/49=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $39,711 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/49=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.394%, max drawdown -13.244%, 30m change 16.394%, first touch SL, hypothetical exit STOP -14.962% → LOSS
