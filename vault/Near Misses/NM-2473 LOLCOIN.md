---
near_miss: "NM-2473"
symbol: "LOLCOIN"
contract: "0x77eFf13C21ff2319F8D9159677aFa74CaeD89137"
detected_at: "2026-12-19T20:55:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 123/94=1.31 (need >=2)"
margin_diff: -0.691
margin_diff_pct: -34.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.72
max_drawdown_pct: 0.0
chg_30m_pct: 12.72
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.488
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2473 LOLCOIN

Coin: [[LOLCOIN-77ef9137]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 123/94=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +136% (need +50..+300), 1h +863% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.02 (need >=0.82)
- [[Rule F3]] PASS: liq $31,542 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 123/94=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.72%, max drawdown 0.0%, 30m change 12.72%, first touch neither, hypothetical exit TIME_30M 10.488% → WIN
