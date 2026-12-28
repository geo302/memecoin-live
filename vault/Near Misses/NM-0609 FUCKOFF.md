---
near_miss: "NM-0609"
symbol: "FUCKOFF"
contract: "0xC5A3C2f49E110acaa2F8C92E9944Fa0B82FC3b84"
detected_at: "2026-12-13T08:34:47-05:00"
failed_check: "F1"
failed_detail: "5m +586% (need +50..+300), 1h +586% (need <= +3500)"
margin_diff: 286.0
margin_diff_pct: 95.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.752
max_drawdown_pct: -7.664
chg_30m_pct: -6.97
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -8.812
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0609 FUCKOFF

Coin: [[FUCKOFF-c5a33b84]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +586% (need +50..+300), 1h +586% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +586% (need +50..+300), 1h +586% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $25,157 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/27=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.86 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.752%, max drawdown -7.664%, 30m change -6.97%, first touch neither, hypothetical exit F6_TIME -8.812% → LOSS
