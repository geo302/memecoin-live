---
near_miss: "NM-0266"
symbol: "你好"
contract: "0xf33D2A4e7a348458DE218125b7670bb0E316b777"
detected_at: "2026-12-08T06:04:40-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.215
margin_diff_pct: -26.22
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.622
max_drawdown_pct: -0.699
chg_30m_pct: 2.622
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.59
hypothetical_outcome: "WIN"
smart_wallet_count: 55
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0266 coin

Coin: [[coin-f33db777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +60.71% (need +50..+300), 1h +263% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $22,099 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 100/45=2.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.622%, max drawdown -0.699%, 30m change 2.622%, first touch neither, hypothetical exit F6_TIME 0.59% → WIN
