---
near_miss: "NM-0579"
symbol: "Linda"
contract: "0x4Fd5B0af3731f1179a83c66361F00caeDcf522b4"
detected_at: "2026-12-13T04:01:36-05:00"
failed_check: "F1"
failed_detail: "5m +450% (need +50..+300), 1h +450% (need <= +3500)"
margin_diff: 150.0
margin_diff_pct: 50.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.102
max_drawdown_pct: 0.0
chg_30m_pct: 23.666
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.605
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0579 Linda

Coin: [[Linda-4fd522b4]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +450% (need +50..+300), 1h +450% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +450% (need +50..+300), 1h +450% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $22,694 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/27=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.102%, max drawdown 0.0%, 30m change 23.666%, first touch TP, hypothetical exit TP 23.605% → WIN
