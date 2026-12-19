---
near_miss: "NM-1824"
symbol: "WALTER"
contract: "0xF57360cfAda83c35F4A47b2B905250fb88b035c8"
detected_at: "2026-12-18T12:55:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/52=1.75 (need >=2)"
margin_diff: -0.25
margin_diff_pct: -12.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.987
max_drawdown_pct: 0.0
chg_30m_pct: 13.987
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.73
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1824 WALTER

Coin: [[WALTER-f57335c8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/52=1.75 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +236% (need +50..+300), 1h +597% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.66 (need >=0.82)
- [[Rule F3]] PASS: liq $25,686 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/52=1.75 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.987%, max drawdown 0.0%, 30m change 13.987%, first touch neither, hypothetical exit TIME_30M 11.73% → WIN
