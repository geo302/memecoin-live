---
near_miss: "NM-0466"
symbol: "PARK"
contract: "0x443816d54d22417daB517D979E0336fc6EDbEe9A"
detected_at: "2026-12-12T10:57:15-05:00"
failed_check: "F1"
failed_detail: "5m +442% (need +50..+300), 1h +442% (need <= +3500)"
margin_diff: 142.0
margin_diff_pct: 47.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.981
max_drawdown_pct: 0.0
chg_30m_pct: 11.981
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.763
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0466 PARK

Coin: [[PARK-4438ee9a]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +442% (need +50..+300), 1h +442% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +442% (need +50..+300), 1h +442% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $22,289 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/26=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.981%, max drawdown 0.0%, 30m change 11.981%, first touch neither, hypothetical exit TIME_30M 9.763% → WIN
