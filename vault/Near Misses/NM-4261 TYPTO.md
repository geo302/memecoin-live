---
near_miss: "NM-4261"
symbol: "TYPTO"
contract: "0x99F01e097964a81c0BD0a6aa1300BcbfFec6Cb84"
detected_at: "2026-12-24T08:38:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 323/265=1.22 (need >=2)"
margin_diff: -0.781
margin_diff_pct: -39.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.324
max_drawdown_pct: -16.357
chg_30m_pct: 12.656
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.077
hypothetical_outcome: "LOSS"
smart_wallet_count: 73
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4261 TYPTO

Coin: [[TYPTO-99f0cb84]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 323/265=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +51.16% (need +50..+300), 1h +134% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.34 (need >=0.82)
- [[Rule F3]] PASS: liq $49,381 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 323/265=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 30.324%, max drawdown -16.357%, 30m change 12.656%, first touch SL, hypothetical exit STOP -13.077% → LOSS
