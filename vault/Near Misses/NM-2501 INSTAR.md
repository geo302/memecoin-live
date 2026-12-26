---
near_miss: "NM-2501"
symbol: "INSTAR"
contract: "0xd02829CA4fcC7b5a822063015c180b363e9cE5c3"
detected_at: "2026-12-19T22:17:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/62=1.16 (need >=2)"
margin_diff: -0.839
margin_diff_pct: -41.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.258
max_drawdown_pct: 0.0
chg_30m_pct: 13.258
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.015
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2501 INSTAR

Coin: [[INSTAR-d028e5c3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/62=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $37,302 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/62=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.258%, max drawdown 0.0%, 30m change 13.258%, first touch neither, hypothetical exit TIME_30M 11.015% → WIN
