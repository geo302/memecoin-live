---
near_miss: "NM-2144"
symbol: "fibonacci"
contract: "0xE2Cf9ab8257efE0FECCA80617EA23A4326F0F8E4"
detected_at: "2026-12-19T04:44:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 103/60=1.72 (need >=2)"
margin_diff: -0.283
margin_diff_pct: -14.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -10.325
chg_30m_pct: -2.342
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.1
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2144 fibonacci

Coin: [[fibonacci-e2cff8e4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 103/60=1.72 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +237% (need +50..+300), 1h +1036% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.82 (need >=0.82)
- [[Rule F3]] PASS: liq $34,335 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 103/60=1.72 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -10.325%, 30m change -2.342%, first touch SL, hypothetical exit STOP -12.1% → LOSS
