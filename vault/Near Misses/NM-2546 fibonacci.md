---
near_miss: "NM-2546"
symbol: "fibonacci"
contract: "0x4431ea7Ea17C1D6FED4FA54A84B6ac537DE5c2C1"
detected_at: "2026-12-20T00:50:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/69=1.25 (need >=2)"
margin_diff: -0.754
margin_diff_pct: -37.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.614
max_drawdown_pct: 0.0
chg_30m_pct: 9.23
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 7.067
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2546 fibonacci

Coin: [[fibonacci-4431c2c1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/69=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +227% (need +50..+300), 1h +227% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $41,967 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/69=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.614%, max drawdown 0.0%, 30m change 9.23%, first touch neither, hypothetical exit TIME_30M 7.067% → WIN
