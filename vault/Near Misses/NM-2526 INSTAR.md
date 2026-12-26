---
near_miss: "NM-2526"
symbol: "INSTAR"
contract: "0x82307aC47789e55A2a1C587100694219081a38e9"
detected_at: "2026-12-19T23:33:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/61=1.23 (need >=2)"
margin_diff: -0.77
margin_diff_pct: -38.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.171
max_drawdown_pct: -12.114
chg_30m_pct: 10.171
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.855
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2526 INSTAR

Coin: [[INSTAR-823038e9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/61=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +201% (need +50..+300), 1h +201% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $40,340 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/61=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.171%, max drawdown -12.114%, 30m change 10.171%, first touch SL, hypothetical exit STOP -13.855% → LOSS
