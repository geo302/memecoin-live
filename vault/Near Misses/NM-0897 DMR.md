---
near_miss: "NM-0897"
symbol: "DMR"
contract: "0x636090933F0F979fc85Ad522650968f8577F665c"
detected_at: "2026-12-15T19:46:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/74=1.08 (need >=2)"
margin_diff: -0.919
margin_diff_pct: -45.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.748
max_drawdown_pct: 0.0
chg_30m_pct: 3.748
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.694
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0897 DMR

Coin: [[DMR-6360665c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/74=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $35,370 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/74=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.748%, max drawdown 0.0%, 30m change 3.748%, first touch neither, hypothetical exit F6_TIME 1.694% → WIN
