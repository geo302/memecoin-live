---
near_miss: "NM-2219"
symbol: "WHOSRIGHT"
contract: "0xccB7C8564c24E3378B1b2f2C64475A2573F1458A"
detected_at: "2026-12-19T08:13:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 125/77=1.62 (need >=2)"
margin_diff: -0.377
margin_diff_pct: -18.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -12.831
chg_30m_pct: -1.113
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.558
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2219 WHOSRIGHT

Coin: [[WHOSRIGHT-ccb7458a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 125/77=1.62 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +299% (need +50..+300), 1h +1043% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.83 (need >=0.82)
- [[Rule F3]] PASS: liq $34,363 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 125/77=1.62 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -12.831%, 30m change -1.113%, first touch SL, hypothetical exit STOP -14.558% → LOSS
