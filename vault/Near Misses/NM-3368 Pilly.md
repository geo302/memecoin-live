---
near_miss: "NM-3368"
symbol: "Pilly"
contract: "0x1FdBEF8Cd029e41955B86cEb6bA1A9E2e7D94074"
detected_at: "2026-12-22T02:34:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/75=1.11 (need >=2)"
margin_diff: -0.893
margin_diff_pct: -44.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.657
max_drawdown_pct: 0.0
chg_30m_pct: 35.657
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.971
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3368 Pilly

Coin: [[Pilly-1fdb4074]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/75=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $37,636 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/75=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 35.657%, max drawdown 0.0%, 30m change 35.657%, first touch TP, hypothetical exit TP 32.971% → WIN
