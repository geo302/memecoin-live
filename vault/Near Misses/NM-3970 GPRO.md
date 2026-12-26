---
near_miss: "NM-3970"
symbol: "GPRO"
contract: "0x8e4AdF89967c96deB1e81CDc77e89CD9229Cf40a"
detected_at: "2026-12-23T16:09:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/75=1.04 (need >=2)"
margin_diff: -0.96
margin_diff_pct: -48.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.929
max_drawdown_pct: 0.0
chg_30m_pct: 38.929
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.388
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3970 GPRO

Coin: [[GPRO-8e4af40a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/75=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.16 (need >=0.82)
- [[Rule F3]] PASS: liq $37,421 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/75=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 38.929%, max drawdown 0.0%, 30m change 38.929%, first touch TP, hypothetical exit TP 21.388% → WIN
