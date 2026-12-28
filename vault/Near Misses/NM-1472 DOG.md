---
near_miss: "NM-1472"
symbol: "DOG"
contract: "0x02A89A96dd975d6cE0c4884C8a022ba0FfaEA377"
detected_at: "2026-12-17T13:45:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/56=1.50 (need >=2)"
margin_diff: -0.5
margin_diff_pct: -25.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -5.301
chg_30m_pct: -0.359
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.332
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1472 DOG

Coin: [[DOG-02a8a377]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/56=1.50 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +91.93% (need +50..+300), 1h +609% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.60 (need >=0.82)
- [[Rule F3]] PASS: liq $25,745 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/56=1.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -5.301%, 30m change -0.359%, first touch neither, hypothetical exit F6_TIME -2.332% → LOSS
