---
near_miss: "NM-3977"
symbol: "MRBEAST"
contract: "0xd07FB9fa8d384D145Dd63d7d5eC4E4d84bDEf007"
detected_at: "2026-12-23T16:37:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/66=1.15 (need >=2)"
margin_diff: -0.848
margin_diff_pct: -42.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.285
max_drawdown_pct: -3.114
chg_30m_pct: 6.285
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.181
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3977 MRBEAST

Coin: [[MRBEAST-d07ff007]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/66=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +210% (need +50..+300), 1h +210% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $40,187 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/66=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.285%, max drawdown -3.114%, 30m change 6.285%, first touch neither, hypothetical exit F6_TIME 4.181% → WIN
