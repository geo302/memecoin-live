---
near_miss: "NM-2870"
symbol: "ETHCH"
contract: "0x0D69c32ddDdC1A3dC20751cBAd3Cc2F970C2A4c2"
detected_at: "2026-12-20T16:53:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/78=1.15 (need >=2)"
margin_diff: -0.846
margin_diff_pct: -42.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.024
max_drawdown_pct: 0.0
chg_30m_pct: 3.325
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.279
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2870 ETHCH

Coin: [[ETHCH-0d69a4c2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/78=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +228% (need +50..+300), 1h +228% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $41,822 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/78=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.024%, max drawdown 0.0%, 30m change 3.325%, first touch neither, hypothetical exit F6_TIME 1.279% → WIN
