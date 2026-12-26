---
near_miss: "NM-3798"
symbol: "CookingCat"
contract: "0xB744ccdD28599E4BC86993d1c9b7495830B44B07"
detected_at: "2026-12-23T05:00:24-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.64 (need >=0.82)"
margin_diff: -0.183
margin_diff_pct: -22.32
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 305.049
max_drawdown_pct: -7.347
chg_30m_pct: 276.79
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 42.007
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3798 CookingCat

Coin: [[CookingCat-b7444b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.64 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +246% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.64 (need >=0.82)
- [[Rule F3]] PASS: liq $20,812 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 73/32=2.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 305.049%, max drawdown -7.347%, 30m change 276.79%, first touch TP, hypothetical exit TP 42.007% → WIN
