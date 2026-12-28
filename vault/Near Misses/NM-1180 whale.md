---
near_miss: "NM-1180"
symbol: "whale"
contract: "0x2DC5ba9C694b6855Ab237F9b0688e7CC56a2334F"
detected_at: "2026-12-16T18:24:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/66=1.20 (need >=2)"
margin_diff: -0.803
margin_diff_pct: -40.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.328
max_drawdown_pct: 0.0
chg_30m_pct: 6.328
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.222
hypothetical_outcome: "WIN"
smart_wallet_count: 43
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1180 whale

Coin: [[whale-2dc5334f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/66=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $36,284 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/66=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.328%, max drawdown 0.0%, 30m change 6.328%, first touch neither, hypothetical exit F6_TIME 4.222% → WIN
