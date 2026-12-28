---
near_miss: "NM-4737"
symbol: "TAPP"
contract: "0x117f85278AfA3EfeB2823f2aC35ecEC0C27268E1"
detected_at: "2026-12-25T14:09:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/63=1.29 (need >=2)"
margin_diff: -0.714
margin_diff_pct: -35.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.842
max_drawdown_pct: -0.585
chg_30m_pct: 15.842
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.548
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4737 TAPP

Coin: [[TAPP-117f68e1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/63=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +275% (need +50..+300), 1h +275% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $45,884 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/63=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.842%, max drawdown -0.585%, 30m change 15.842%, first touch neither, hypothetical exit TIME_30M 13.548% → WIN
