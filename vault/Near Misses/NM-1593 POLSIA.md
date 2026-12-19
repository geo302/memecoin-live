---
near_miss: "NM-1593"
symbol: "POLSIA"
contract: "0xe845403E25Eb46fC47CDB2F8F4935Aa9E7B887B3"
detected_at: "2026-12-17T20:53:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/56=1.29 (need >=2)"
margin_diff: -0.714
margin_diff_pct: -35.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.127
max_drawdown_pct: 0.0
chg_30m_pct: 0.558
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -1.433
hypothetical_outcome: "LOSS"
smart_wallet_count: 17
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1593 POLSIA

Coin: [[POLSIA-e84587b3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/56=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $37,600 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/56=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.127%, max drawdown 0.0%, 30m change 0.558%, first touch neither, hypothetical exit BREAKEVEN -1.433% → LOSS
