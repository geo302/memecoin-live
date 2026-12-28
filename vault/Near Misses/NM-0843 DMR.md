---
near_miss: "NM-0843"
symbol: "DMR"
contract: "0x62b6331Bfb437DAcA9f2862a1fB4C9A42a611B59"
detected_at: "2026-12-15T15:05:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/78=1.18 (need >=2)"
margin_diff: -0.821
margin_diff_pct: -41.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.512
max_drawdown_pct: 0.0
chg_30m_pct: 3.512
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.462
hypothetical_outcome: "WIN"
smart_wallet_count: 20
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0843 DMR

Coin: [[DMR-62b61b59]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/78=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +207% (need +50..+300), 1h +207% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $37,103 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/78=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.512%, max drawdown 0.0%, 30m change 3.512%, first touch neither, hypothetical exit F6_TIME 1.462% → WIN
