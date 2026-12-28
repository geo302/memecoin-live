---
near_miss: "NM-0678"
symbol: "ETCHY"
contract: "0x410ADC959e2C4334ABa8322697939e3607CFe343"
detected_at: "2026-12-14T00:44:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/49=1.86 (need >=2)"
margin_diff: -0.143
margin_diff_pct: -7.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -5.969
chg_30m_pct: -0.433
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.404
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0678 ETCHY

Coin: [[ETCHY-410ae343]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/49=1.86 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +644% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.60 (need >=0.82)
- [[Rule F3]] PASS: liq $26,142 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/49=1.86 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -5.969%, 30m change -0.433%, first touch neither, hypothetical exit F6_TIME -2.404% → LOSS
