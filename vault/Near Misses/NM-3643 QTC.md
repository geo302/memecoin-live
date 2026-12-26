---
near_miss: "NM-3643"
symbol: "QTC"
contract: "0x5117Db40FAF9Ccc8964DE0AF152cc0AF74545993"
detected_at: "2026-12-22T19:34:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/82=1.15 (need >=2)"
margin_diff: -0.854
margin_diff_pct: -42.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.18
chg_30m_pct: -1.18
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.137
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3643 QTC

Coin: [[QTC-51175993]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/82=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +224% (need +50..+300), 1h +224% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.20 (need >=0.82)
- [[Rule F3]] PASS: liq $41,411 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/82=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.18%, 30m change -1.18%, first touch neither, hypothetical exit F6_TIME -3.137% → LOSS
