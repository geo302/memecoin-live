---
near_miss: "NM-0521"
symbol: "SOVRA"
contract: "0x3B381A7d324d0Dcd8225f879D2963125518854A5"
detected_at: "2026-12-12T19:05:49-05:00"
failed_check: "F1"
failed_detail: "5m +461% (need +50..+300), 1h +461% (need <= +3500)"
margin_diff: 161.0
margin_diff_pct: 53.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.578
max_drawdown_pct: 0.0
chg_30m_pct: 16.578
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.269
hypothetical_outcome: "WIN"
smart_wallet_count: 26
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0521 SOVRA

Coin: [[SOVRA-3b3854a5]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +461% (need +50..+300), 1h +461% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +461% (need +50..+300), 1h +461% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $22,514 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 53/25=2.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.578%, max drawdown 0.0%, 30m change 16.578%, first touch neither, hypothetical exit TIME_30M 14.269% → WIN
