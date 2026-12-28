---
near_miss: "NM-0618"
symbol: "BIRD"
contract: "0x49377119B24585B8cf1f64Bb0f92b2eBeED238A3"
detected_at: "2026-12-13T09:40:02-05:00"
failed_check: "F1"
failed_detail: "5m +544% (need +50..+300), 1h +544% (need <= +3500)"
margin_diff: 244.0
margin_diff_pct: 81.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.988
max_drawdown_pct: 0.0
chg_30m_pct: 1.988
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.031
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0618 BIRD

Coin: [[BIRD-493738a3]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +544% (need +50..+300), 1h +544% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +544% (need +50..+300), 1h +544% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $24,444 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 55/27=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.988%, max drawdown 0.0%, 30m change 1.988%, first touch neither, hypothetical exit F6_TIME -0.031% → LOSS
