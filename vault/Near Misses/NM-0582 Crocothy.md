---
near_miss: "NM-0582"
symbol: "Crocothy"
contract: "0x9b38e41D89572C4F4d28Da91Bac0fdAE4D4cafdC"
detected_at: "2026-12-13T04:37:16-05:00"
failed_check: "F1"
failed_detail: "5m +521% (need +50..+300), 1h +521% (need <= +3500)"
margin_diff: 221.0
margin_diff_pct: 73.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.216
max_drawdown_pct: 0.0
chg_30m_pct: 4.216
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.152
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0582 Crocothy

Coin: [[Crocothy-9b38afdc]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +521% (need +50..+300), 1h +521% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +521% (need +50..+300), 1h +521% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $24,105 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/29=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.99 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.216%, max drawdown 0.0%, 30m change 4.216%, first touch neither, hypothetical exit F6_TIME 2.152% → WIN
