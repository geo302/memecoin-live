---
near_miss: "NM-4476"
symbol: "call"
contract: "0xB38F412A8038B8f1A332c4917D34F8a6E079082c"
detected_at: "2026-12-24T21:10:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/64=1.25 (need >=2)"
margin_diff: -0.75
margin_diff_pct: -37.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.492
chg_30m_pct: -1.492
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.443
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4476 call

Coin: [[call-b38f082c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/64=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +297% (need +50..+300), 1h +297% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $47,077 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/64=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.492%, 30m change -1.492%, first touch neither, hypothetical exit F6_TIME -3.443% → LOSS
