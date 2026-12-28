---
near_miss: "NM-1891"
symbol: "BAWK"
contract: "0x931194FC726dB6647EA112FbEA3906c4e737Af76"
detected_at: "2026-12-18T16:06:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/57=1.46 (need >=2)"
margin_diff: -0.544
margin_diff_pct: -27.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -9.089
chg_30m_pct: -9.089
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -10.889
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1891 BAWK

Coin: [[BAWK-9311af76]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/57=1.46 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +270% (need +50..+300), 1h +595% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.43 (need >=0.82)
- [[Rule F3]] PASS: liq $25,651 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/57=1.46 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -9.089%, 30m change -9.089%, first touch neither, hypothetical exit F6_TIME -10.889% → LOSS
