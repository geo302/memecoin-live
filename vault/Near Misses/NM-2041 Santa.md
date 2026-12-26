---
near_miss: "NM-2041"
symbol: "Santa"
contract: "0xb2c0dD1EEA41Ca15fA6430F24d4Df49f3AB2dD36"
detected_at: "2026-12-19T00:00:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/65=1.11 (need >=2)"
margin_diff: -0.892
margin_diff_pct: -44.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.185
max_drawdown_pct: 0.0
chg_30m_pct: 6.642
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 4.531
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2041 Santa

Coin: [[Santa-b2c0dd36]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/65=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +180% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $39,221 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/65=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.185%, max drawdown 0.0%, 30m change 6.642%, first touch neither, hypothetical exit TIME_30M 4.531% → WIN
