---
near_miss: "NM-1904"
symbol: "AGI"
contract: "0x9DC286E5383d20FC4071cF77dd16dCbcF4651abf"
detected_at: "2026-12-18T16:44:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/78=1.13 (need >=2)"
margin_diff: -0.872
margin_diff_pct: -43.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.475
max_drawdown_pct: 0.0
chg_30m_pct: 14.475
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.208
hypothetical_outcome: "WIN"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1904 AGI

Coin: [[AGI-9dc21abf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/78=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $36,996 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/78=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.475%, max drawdown 0.0%, 30m change 14.475%, first touch neither, hypothetical exit TIME_30M 12.208% → WIN
