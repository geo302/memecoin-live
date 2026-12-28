---
near_miss: "NM-0525"
symbol: "crack"
contract: "0x794c6dd3eb21fc3C52392b696E94B37b6f03d38B"
detected_at: "2026-12-12T19:40:27-05:00"
failed_check: "F1"
failed_detail: "5m +357% (need +50..+300), 1h +357% (need <= +3500)"
margin_diff: 57.0
margin_diff_pct: 19.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 18
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0525 crack

Coin: [[crack-794cd38b]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +357% (need +50..+300), 1h +357% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +357% (need +50..+300), 1h +357% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $20,324 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 53/25=2.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
