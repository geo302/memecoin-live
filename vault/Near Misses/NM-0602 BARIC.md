---
near_miss: "NM-0602"
symbol: "BARIC"
contract: "0x18D19690Cf2E05bD584C1808A39d445C888A14EB"
detected_at: "2026-12-13T07:56:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/44=1.91 (need >=2)"
margin_diff: -0.091
margin_diff_pct: -4.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.277
max_drawdown_pct: -11.47
chg_30m_pct: -11.47
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.223
hypothetical_outcome: "LOSS"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0602 BARIC

Coin: [[BARIC-18d114eb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/44=1.91 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +230% (need +50..+300), 1h +596% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.67 (need >=0.82)
- [[Rule F3]] PASS: liq $25,253 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/44=1.91 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.277%, max drawdown -11.47%, 30m change -11.47%, first touch SL, hypothetical exit STOP -13.223% → LOSS
