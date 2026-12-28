---
near_miss: "NM-1153"
symbol: "BEANIE"
contract: "0xBc5Ec4B207dC87CCF3fd8a6E7dB75F6cd0cEe7C2"
detected_at: "2026-12-16T16:13:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/68=1.12 (need >=2)"
margin_diff: -0.882
margin_diff_pct: -44.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.09
max_drawdown_pct: -4.793
chg_30m_pct: 9.299
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 7.135
hypothetical_outcome: "WIN"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1153 BEANIE

Coin: [[BEANIE-bc5ee7c2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/68=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $33,718 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/68=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.09%, max drawdown -4.793%, 30m change 9.299%, first touch neither, hypothetical exit TIME_30M 7.135% → WIN
