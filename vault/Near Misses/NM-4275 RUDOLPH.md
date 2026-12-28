---
near_miss: "NM-4275"
symbol: "RUDOLPH"
contract: "0xb7CF1F264BAB363684991F5e649C4B6F72842510"
detected_at: "2026-12-24T09:23:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/53=1.21 (need >=2)"
margin_diff: -0.792
margin_diff_pct: -39.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.801
max_drawdown_pct: 0.0
chg_30m_pct: 25.801
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.31
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4275 RUDOLPH

Coin: [[RUDOLPH-b7cf2510]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/53=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $39,501 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/53=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.801%, max drawdown 0.0%, 30m change 25.801%, first touch TP, hypothetical exit TP 23.31% → WIN
