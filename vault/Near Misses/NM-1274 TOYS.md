---
near_miss: "NM-1274"
symbol: "TOYS"
contract: "0x4bdfF274D23525b43B477659f8b773dd1784D336"
detected_at: "2026-12-17T01:43:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/49=1.24 (need >=2)"
margin_diff: -0.755
margin_diff_pct: -37.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.845
max_drawdown_pct: -0.27
chg_30m_pct: 14.845
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.571
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1274 TOYS

Coin: [[TOYS-4bdfd336]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/49=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $35,393 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/49=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.845%, max drawdown -0.27%, 30m change 14.845%, first touch neither, hypothetical exit TIME_30M 12.571% → WIN
