---
near_miss: "NM-2901"
symbol: "GARY"
contract: "0xB7582FdF32cdDa92c362778D6884de289E0f6aD1"
detected_at: "2026-12-20T18:31:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/64=1.23 (need >=2)"
margin_diff: -0.766
margin_diff_pct: -38.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.357
max_drawdown_pct: 0.0
chg_30m_pct: 28.53
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.717
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2901 GARY

Coin: [[GARY-b7586ad1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/64=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +140% (need +50..+300), 1h +140% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $35,828 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/64=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.357%, max drawdown 0.0%, 30m change 28.53%, first touch TP, hypothetical exit TP 30.717% → WIN
