---
near_miss: "NM-0640"
symbol: "ANT"
contract: "0x25dd20Bb83583dBE809B40036d490b3a58858c02"
detected_at: "2026-12-13T13:39:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/41=1.71 (need >=2)"
margin_diff: -0.293
margin_diff_pct: -14.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0640 ANT

Coin: [[ANT-25dd8c02]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/41=1.71 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +598% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $25,375 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/41=1.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 0.1%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
