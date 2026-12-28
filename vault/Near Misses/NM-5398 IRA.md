---
near_miss: "NM-5398"
symbol: "IRA"
contract: "0xB688E7E72c09D5DF0ba285955c3cf687C1Ed79AF"
detected_at: "2026-12-27T08:09:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/42=1.38 (need >=2)"
margin_diff: -0.619
margin_diff_pct: -30.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.629
max_drawdown_pct: -8.708
chg_30m_pct: -8.708
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -10.516
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5398 IRA

Coin: [[IRA-b68879af]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/42=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $41,365 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/42=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.629%, max drawdown -8.708%, 30m change -8.708%, first touch neither, hypothetical exit F6_TIME -10.516% → LOSS
