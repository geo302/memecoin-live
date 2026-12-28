---
near_miss: "NM-1266"
symbol: "GENOME"
contract: "0xbe3bb044217B32DB27ab06eF66bAE87e0DfCF7EE"
detected_at: "2026-12-17T01:00:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/75=1.13 (need >=2)"
margin_diff: -0.867
margin_diff_pct: -43.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.489
max_drawdown_pct: 0.0
chg_30m_pct: 25.489
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.004
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1266 GENOME

Coin: [[GENOME-be3bf7ee]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/75=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $35,972 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/75=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.489%, max drawdown 0.0%, 30m change 25.489%, first touch TP, hypothetical exit TP 23.004% → WIN
