---
near_miss: "NM-0851"
symbol: "DMR"
contract: "0x61C2a099109c3aE51a52f77f9a243d10B8cb6dD9"
detected_at: "2026-12-15T15:41:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/75=1.15 (need >=2)"
margin_diff: -0.853
margin_diff_pct: -42.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.324
max_drawdown_pct: -7.666
chg_30m_pct: -7.666
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -9.494
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0851 DMR

Coin: [[DMR-61c26dd9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/75=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $34,878 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/75=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.324%, max drawdown -7.666%, 30m change -7.666%, first touch neither, hypothetical exit F6_TIME -9.494% → LOSS
