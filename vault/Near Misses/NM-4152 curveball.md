---
near_miss: "NM-4152"
symbol: "curveball"
contract: "0x2Bb630392E2192E3Da76b4533b4586424a91e0c9"
detected_at: "2026-12-24T03:03:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/65=1.11 (need >=2)"
margin_diff: -0.892
margin_diff_pct: -44.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.985
max_drawdown_pct: 0.0
chg_30m_pct: 14.985
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.708
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4152 curveball

Coin: [[curveball-2bb6e0c9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/65=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +180% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $39,115 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/65=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.985%, max drawdown 0.0%, 30m change 14.985%, first touch neither, hypothetical exit TIME_30M 12.708% → WIN
