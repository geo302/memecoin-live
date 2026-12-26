---
near_miss: "NM-2792"
symbol: "Flywheel"
contract: "0x6b93F31F03267bF9660A6B40eF1ddc166517b8d4"
detected_at: "2026-12-20T13:24:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/71=1.18 (need >=2)"
margin_diff: -0.817
margin_diff_pct: -40.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.272
max_drawdown_pct: 0.0
chg_30m_pct: 9.272
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.108
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2792 Flywheel

Coin: [[Flywheel-6b93b8d4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/71=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +220% (need +50..+300), 1h +220% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $41,520 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/71=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.272%, max drawdown 0.0%, 30m change 9.272%, first touch neither, hypothetical exit F6_TIME 7.108% → WIN
