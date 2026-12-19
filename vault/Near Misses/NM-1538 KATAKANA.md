---
near_miss: "NM-1538"
symbol: "KATAKANA"
contract: "0x9Aef0b03BB311E8d98CD34533b04c7eB42D46172"
detected_at: "2026-12-17T17:33:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/54=1.22 (need >=2)"
margin_diff: -0.778
margin_diff_pct: -38.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.033
max_drawdown_pct: 0.0
chg_30m_pct: 19.033
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.676
hypothetical_outcome: "WIN"
smart_wallet_count: 21
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1538 KATAKANA

Coin: [[KATAKANA-9aef6172]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/54=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $33,750 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/54=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.033%, max drawdown 0.0%, 30m change 19.033%, first touch neither, hypothetical exit TIME_30M 16.676% → WIN
