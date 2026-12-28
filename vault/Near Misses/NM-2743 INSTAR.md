---
near_miss: "NM-2743"
symbol: "INSTAR"
contract: "0x994B116E77D39bce171a7d205Da0128012cE26Dd"
detected_at: "2026-12-20T11:14:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 140/110=1.27 (need >=2)"
margin_diff: -0.727
margin_diff_pct: -36.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.179
max_drawdown_pct: -9.833
chg_30m_pct: 0.179
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.619
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2743 INSTAR

Coin: [[INSTAR-994b26dd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 140/110=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +251% (need +50..+300), 1h +937% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.74 (need >=0.82)
- [[Rule F3]] PASS: liq $32,128 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 140/110=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.179%, max drawdown -9.833%, 30m change 0.179%, first touch SL, hypothetical exit STOP -11.619% → LOSS
