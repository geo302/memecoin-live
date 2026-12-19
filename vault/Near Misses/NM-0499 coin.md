---
near_miss: "NM-0499"
symbol: "⏸️"
contract: "0xeF4A9F5F4400Ae9afe5cF80E58fa3615cBe5F692"
detected_at: "2026-12-12T15:33:12-05:00"
failed_check: "F1"
failed_detail: "5m +503% (need +50..+300), 1h +503% (need <= +3500)"
margin_diff: 203.0
margin_diff_pct: 67.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.281
max_drawdown_pct: -4.68
chg_30m_pct: 0.719
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.275
hypothetical_outcome: "LOSS"
smart_wallet_count: 23
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0499 coin

Coin: [[coin-ef4af692]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +503% (need +50..+300), 1h +503% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +503% (need +50..+300), 1h +503% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $23,367 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 57/27=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.281%, max drawdown -4.68%, 30m change 0.719%, first touch neither, hypothetical exit F6_TIME -1.275% → LOSS
