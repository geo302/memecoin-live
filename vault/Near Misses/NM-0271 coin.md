---
near_miss: "NM-0271"
symbol: "你好"
contract: "0x30dCB336e250b9670d5bC604085641EB1A0FC777"
detected_at: "2026-12-08T06:53:20-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.21
margin_diff_pct: -25.61
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.853
max_drawdown_pct: 0.0
chg_30m_pct: 6.853
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.737
hypothetical_outcome: "WIN"
smart_wallet_count: 49
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0271 coin

Coin: [[coin-30dcc777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +233% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $21,292 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 88/41=2.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.9 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.853%, max drawdown 0.0%, 30m change 6.853%, first touch neither, hypothetical exit F6_TIME 4.737% → WIN
