---
near_miss: "NM-1144"
symbol: "BEANIE"
contract: "0x850D9995Ca84FE5A87C77Dc5adf55aa6395BEAf1"
detected_at: "2026-12-16T15:25:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/61=1.26 (need >=2)"
margin_diff: -0.738
margin_diff_pct: -36.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.706
max_drawdown_pct: 0.0
chg_30m_pct: 33.706
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.258
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1144 BEANIE

Coin: [[BEANIE-850deaf1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/61=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $33,020 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/61=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 24.0%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 33.706%, max drawdown 0.0%, 30m change 33.706%, first touch TP, hypothetical exit TP 27.258% → WIN
