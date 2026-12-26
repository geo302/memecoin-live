---
near_miss: "NM-1609"
symbol: "LOVE"
contract: "0x2EA9A013e3B602545b38Cd96C1818db686b9b2A3"
detected_at: "2026-12-17T22:24:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/61=1.21 (need >=2)"
margin_diff: -0.787
margin_diff_pct: -39.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.429
max_drawdown_pct: 0.0
chg_30m_pct: 15.117
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.837
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1609 LOVE

Coin: [[LOVE-2ea9b2a3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/61=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +228% (need +50..+300), 1h +228% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $38,745 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/61=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.429%, max drawdown 0.0%, 30m change 15.117%, first touch neither, hypothetical exit TIME_30M 12.837% → WIN
