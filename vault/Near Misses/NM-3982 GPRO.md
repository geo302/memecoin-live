---
near_miss: "NM-3982"
symbol: "GPRO"
contract: "0xd74d08C8C137E1D0A65a87699F842ed8FF6BA1d7"
detected_at: "2026-12-23T17:00:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/59=1.31 (need >=2)"
margin_diff: -0.695
margin_diff_pct: -34.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.776
max_drawdown_pct: -2.324
chg_30m_pct: 3.84
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 1.784
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3982 GPRO

Coin: [[GPRO-d74da1d7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/59=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +247% (need +50..+300), 1h +247% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $42,499 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/59=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.776%, max drawdown -2.324%, 30m change 3.84%, first touch neither, hypothetical exit TIME_30M 1.784% → WIN
