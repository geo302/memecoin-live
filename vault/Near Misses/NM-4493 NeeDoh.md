---
near_miss: "NM-4493"
symbol: "NeeDoh"
contract: "0xf85a1853D33afcE1BD7479f50685310779bAAe9E"
detected_at: "2026-12-24T22:19:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 56/47=1.19 (need >=2)"
margin_diff: -0.809
margin_diff_pct: -40.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.29
max_drawdown_pct: 0.0
chg_30m_pct: 18.29
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.947
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4493 NeeDoh

Coin: [[NeeDoh-f85aae9e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 56/47=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $39,782 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 56/47=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.29%, max drawdown 0.0%, 30m change 18.29%, first touch neither, hypothetical exit TIME_30M 15.947% → WIN
