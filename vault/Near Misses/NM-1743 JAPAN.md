---
near_miss: "NM-1743"
symbol: "JAPAN"
contract: "0xB290aF3D03b496b60E46d48B078e7f0d6E834284"
detected_at: "2026-12-18T08:27:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/55=1.64 (need >=2)"
margin_diff: -0.364
margin_diff_pct: -18.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -0.45
chg_30m_pct: -0.45
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.421
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1743 JAPAN

Coin: [[JAPAN-b2904284]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/55=1.64 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +637% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.47 (need >=0.82)
- [[Rule F3]] PASS: liq $25,207 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/55=1.64 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -0.45%, 30m change -0.45%, first touch neither, hypothetical exit F6_TIME -2.421% → LOSS
