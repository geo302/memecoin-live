---
near_miss: "NM-4930"
symbol: "FMM"
contract: "0x2d87B49886B9dFe8b7CBe1bbe395146f849FF697"
detected_at: "2026-12-26T00:23:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/56=1.29 (need >=2)"
margin_diff: -0.714
margin_diff_pct: -35.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.682
max_drawdown_pct: 0.0
chg_30m_pct: 14.682
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.411
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4930 FMM

Coin: [[FMM-2d87f697]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/56=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +251% (need +50..+300), 1h +251% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $43,918 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/56=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.682%, max drawdown 0.0%, 30m change 14.682%, first touch neither, hypothetical exit TIME_30M 12.411% → WIN
