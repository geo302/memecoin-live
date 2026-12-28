---
near_miss: "NM-2422"
symbol: "OSTR"
contract: "0x1Ac07918755eA7eB503a5e348ad5408964cDfE4E"
detected_at: "2026-12-19T18:19:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/75=1.19 (need >=2)"
margin_diff: -0.813
margin_diff_pct: -40.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.538
max_drawdown_pct: -8.564
chg_30m_pct: 18.538
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.191
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2422 OSTR

Coin: [[OSTR-1ac0fe4e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/75=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +227% (need +50..+300), 1h +227% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $42,431 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/75=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.538%, max drawdown -8.564%, 30m change 18.538%, first touch neither, hypothetical exit TIME_30M 16.191% → WIN
