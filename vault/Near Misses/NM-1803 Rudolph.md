---
near_miss: "NM-1803"
symbol: "Rudolph"
contract: "0x3845BaA66e801Cfe1479D4F1aEE97e86da842062"
detected_at: "2026-12-18T11:55:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/54=1.65 (need >=2)"
margin_diff: -0.352
margin_diff_pct: -17.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.893
max_drawdown_pct: 0.0
chg_30m_pct: 4.788
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.713
hypothetical_outcome: "WIN"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1803 Rudolph

Coin: [[Rudolph-38452062]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/54=1.65 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +583% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.59 (need >=0.82)
- [[Rule F3]] PASS: liq $25,612 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/54=1.65 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.88 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.893%, max drawdown 0.0%, 30m change 4.788%, first touch neither, hypothetical exit F6_TIME 2.713% → WIN
