---
near_miss: "NM-1049"
symbol: "BROK"
contract: "0x790683C94FB8f206Ef6526B7F6e90c691F01fC34"
detected_at: "2026-12-16T07:41:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/73=1.21 (need >=2)"
margin_diff: -0.795
margin_diff_pct: -39.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.665
max_drawdown_pct: 0.0
chg_30m_pct: 5.665
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.573
hypothetical_outcome: "WIN"
smart_wallet_count: 17
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1049 BROK

Coin: [[BROK-7906fc34]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/73=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +214% (need +50..+300), 1h +214% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $36,673 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/73=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.665%, max drawdown 0.0%, 30m change 5.665%, first touch neither, hypothetical exit F6_TIME 3.573% → WIN
