---
near_miss: "NM-3227"
symbol: "SOLC"
contract: "0x535e84575d6196dBcFa7cba19BBBB09b1976ACe8"
detected_at: "2026-12-21T17:30:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/61=1.31 (need >=2)"
margin_diff: -0.689
margin_diff_pct: -34.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 46.346
max_drawdown_pct: 0.0
chg_30m_pct: 46.346
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 43.448
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3227 SOLC

Coin: [[SOLC-535eace8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/61=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $36,348 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/61=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 46.346%, max drawdown 0.0%, 30m change 46.346%, first touch TP, hypothetical exit TP 43.448% → WIN
