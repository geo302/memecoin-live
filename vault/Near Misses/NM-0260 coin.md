---
near_miss: "NM-0260"
symbol: "你好"
contract: "0x4753E2ba09Be730C2507C1f6E13263c84d861777"
detected_at: "2026-12-08T05:23:20-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.2
margin_diff_pct: -24.39
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.583
max_drawdown_pct: 0.0
chg_30m_pct: 7.583
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.452
hypothetical_outcome: "WIN"
smart_wallet_count: 37
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0260 coin

Coin: [[coin-47531777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +114% (need +50..+300), 1h +256% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $21,814 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 89/41=2.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.583%, max drawdown 0.0%, 30m change 7.583%, first touch neither, hypothetical exit F6_TIME 5.452% → WIN
