---
near_miss: "NM-3442"
symbol: "BUNK"
contract: "0xBFefc06424a16Ba4f21889a5188418f9AE57A444"
detected_at: "2026-12-22T06:20:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/72=1.21 (need >=2)"
margin_diff: -0.792
margin_diff_pct: -39.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.462
max_drawdown_pct: -1.01
chg_30m_pct: 18.462
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.117
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3442 BUNK

Coin: [[BUNK-bfefa444]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/72=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +221% (need +50..+300), 1h +221% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $39,796 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/72=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.462%, max drawdown -1.01%, 30m change 18.462%, first touch neither, hypothetical exit TIME_30M 16.117% → WIN
