---
near_miss: "NM-0685"
symbol: "SIRIUS"
contract: "0x302B50c8a81d076723c213DA6d8cA5ba85A3CC06"
detected_at: "2026-12-14T02:07:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/46=1.85 (need >=2)"
margin_diff: -0.152
margin_diff_pct: -7.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.454
max_drawdown_pct: 0.0
chg_30m_pct: 0.454
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.535
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0685 SIRIUS

Coin: [[SIRIUS-302bcc06]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/46=1.85 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +118% (need +50..+300), 1h +604% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.43 (need >=0.82)
- [[Rule F3]] PASS: liq $25,591 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/46=1.85 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.454%, max drawdown 0.0%, 30m change 0.454%, first touch neither, hypothetical exit F6_TIME -1.535% → LOSS
