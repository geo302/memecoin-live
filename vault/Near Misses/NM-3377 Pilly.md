---
near_miss: "NM-3377"
symbol: "Pilly"
contract: "0x9C2d45bB593681331B7e57173D94fe60E069260a"
detected_at: "2026-12-22T03:04:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/55=1.31 (need >=2)"
margin_diff: -0.691
margin_diff_pct: -34.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.052
max_drawdown_pct: 0.0
chg_30m_pct: 31.034
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.397
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3377 Pilly

Coin: [[Pilly-9c2d260a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/55=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $37,637 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/55=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.052%, max drawdown 0.0%, 30m change 31.034%, first touch TP, hypothetical exit TP 31.397% → WIN
