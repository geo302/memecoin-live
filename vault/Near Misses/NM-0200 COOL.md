---
near_miss: "NM-0200"
symbol: "COOL"
contract: "0xad26B91cEfc9eA37D94F8e54630a78a982C53777"
detected_at: "2026-12-07T15:42:49-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.212
margin_diff_pct: -25.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.613
max_drawdown_pct: -3.942
chg_30m_pct: 18.613
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.264
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0200 COOL

Coin: [[COOL-ad263777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $20,734 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 83/40=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.613%, max drawdown -3.942%, 30m change 18.613%, first touch neither, hypothetical exit TIME_30M 16.264% → WIN
