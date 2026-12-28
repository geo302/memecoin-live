---
near_miss: "NM-2333"
symbol: "SixM"
contract: "0xc7336560E34d87cCdE7a88C914CaAFaf8CDe5256"
detected_at: "2026-12-19T13:44:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/71=1.10 (need >=2)"
margin_diff: -0.901
margin_diff_pct: -45.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.293
max_drawdown_pct: -6.085
chg_30m_pct: 0.293
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.693
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2333 SixM

Coin: [[SixM-c7335256]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/71=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +195% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $39,782 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/71=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.293%, max drawdown -6.085%, 30m change 0.293%, first touch neither, hypothetical exit F6_TIME -1.693% → LOSS
