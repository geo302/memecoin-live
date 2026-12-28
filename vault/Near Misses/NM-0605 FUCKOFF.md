---
near_miss: "NM-0605"
symbol: "FUCKOFF"
contract: "0x00fF35Eea503F50C9DcD1295EA9BB32bd8Fa5cF4"
detected_at: "2026-12-13T08:15:13-05:00"
failed_check: "F1"
failed_detail: "5m +606% (need +50..+300), 1h +606% (need <= +3500)"
margin_diff: 306.0
margin_diff_pct: 102.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -7.208
chg_30m_pct: -5.018
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -6.899
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0605 FUCKOFF

Coin: [[FUCKOFF-00ff5cf4]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +606% (need +50..+300), 1h +606% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +606% (need +50..+300), 1h +606% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $25,422 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/33=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -7.208%, 30m change -5.018%, first touch neither, hypothetical exit F6_TIME -6.899% → LOSS
