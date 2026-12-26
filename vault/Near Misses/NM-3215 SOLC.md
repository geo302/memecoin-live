---
near_miss: "NM-3215"
symbol: "SOLC"
contract: "0xEAD3888f317725B26bE11DF636Af70d2Bf89eB5B"
detected_at: "2026-12-21T16:35:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/63=1.24 (need >=2)"
margin_diff: -0.762
margin_diff_pct: -38.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.604
max_drawdown_pct: -7.456
chg_30m_pct: 27.604
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.077
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3215 SOLC

Coin: [[SOLC-ead3eb5b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/63=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +217% (need +50..+300), 1h +217% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $39,465 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/63=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.604%, max drawdown -7.456%, 30m change 27.604%, first touch TP, hypothetical exit TP 25.077% → WIN
