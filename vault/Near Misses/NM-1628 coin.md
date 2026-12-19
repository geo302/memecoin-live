---
near_miss: "NM-1628"
symbol: "宮百萬"
contract: "0xfEd2A8e65d39F722A55d26B9c8FB84F9a5C00eb0"
detected_at: "2026-12-17T23:56:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/77=1.19 (need >=2)"
margin_diff: -0.805
margin_diff_pct: -40.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.839
max_drawdown_pct: -0.566
chg_30m_pct: -0.566
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.535
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1628 coin

Coin: [[coin-fed20eb0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/77=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $36,916 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/77=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.839%, max drawdown -0.566%, 30m change -0.566%, first touch neither, hypothetical exit F6_TIME -2.535% → LOSS
