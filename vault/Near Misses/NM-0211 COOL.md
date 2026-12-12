---
near_miss: "NM-0211"
symbol: "COOL"
contract: "0x55D9F8A6fbE9bdAdD0104ed6A3263d245d3A8777"
detected_at: "2026-12-07T17:13:23-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.215
margin_diff_pct: -26.22
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.114
max_drawdown_pct: 0.0
chg_30m_pct: 6.114
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.013
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0211 COOL

Coin: [[COOL-55d98777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +128% (need +50..+300), 1h +256% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $21,958 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 89/40=2.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.114%, max drawdown 0.0%, 30m change 6.114%, first touch neither, hypothetical exit F6_TIME 4.013% → WIN
