---
near_miss: "NM-4213"
symbol: "PAIR"
contract: "0xF52Ee57aa635Fe28b5921D4dC2b72a151e429A6E"
detected_at: "2026-12-24T06:11:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/61=1.26 (need >=2)"
margin_diff: -0.738
margin_diff_pct: -36.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.571
max_drawdown_pct: -11.584
chg_30m_pct: 15.571
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.335
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4213 PAIR

Coin: [[PAIR-f52e9a6e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/61=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $41,773 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/61=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.571%, max drawdown -11.584%, 30m change 15.571%, first touch SL, hypothetical exit STOP -13.335% → LOSS
