---
near_miss: "NM-4074"
symbol: "LEAR"
contract: "0xf513063BE9b120Cf29F42fa1bd2E41971689c351"
detected_at: "2026-12-23T22:50:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/62=1.31 (need >=2)"
margin_diff: -0.694
margin_diff_pct: -34.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.246
max_drawdown_pct: -11.736
chg_30m_pct: 5.246
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.484
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4074 LEAR

Coin: [[LEAR-f513c351]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/62=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +222% (need +50..+300), 1h +222% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $41,216 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/62=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.246%, max drawdown -11.736%, 30m change 5.246%, first touch SL, hypothetical exit STOP -13.484% → LOSS
