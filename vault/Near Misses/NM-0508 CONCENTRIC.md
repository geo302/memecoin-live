---
near_miss: "NM-0508"
symbol: "CONCENTRIC"
contract: "0x59251A8103048306cf662D7585495ac1c3B87b17"
detected_at: "2026-12-12T16:53:29-05:00"
failed_check: "F1"
failed_detail: "5m +508% (need +50..+300), 1h +508% (need <= +3500)"
margin_diff: 208.0
margin_diff_pct: 69.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.578
max_drawdown_pct: -3.579
chg_30m_pct: -3.579
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.489
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0508 CONCENTRIC

Coin: [[CONCENTRIC-59257b17]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +508% (need +50..+300), 1h +508% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +508% (need +50..+300), 1h +508% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $23,517 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 60/29=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.578%, max drawdown -3.579%, 30m change -3.579%, first touch neither, hypothetical exit F6_TIME -5.489% → LOSS
