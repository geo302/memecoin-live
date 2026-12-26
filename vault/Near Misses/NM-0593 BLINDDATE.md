---
near_miss: "NM-0593"
symbol: "BLINDDATE"
contract: "0x45c6497D94CfA3b9565435B9db7f402B27Df5c01"
detected_at: "2026-12-13T06:31:36-05:00"
failed_check: "F1"
failed_detail: "5m +522% (need +50..+300), 1h +522% (need <= +3500)"
margin_diff: 222.0
margin_diff_pct: 74.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.35
max_drawdown_pct: -3.165
chg_30m_pct: 3.494
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.445
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0593 BLINDDATE

Coin: [[BLINDDATE-45c65c01]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +522% (need +50..+300), 1h +522% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +522% (need +50..+300), 1h +522% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.26 (need >=0.82)
- [[Rule F3]] PASS: liq $23,977 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 69/34=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.35%, max drawdown -3.165%, 30m change 3.494%, first touch neither, hypothetical exit F6_TIME 1.445% → WIN
