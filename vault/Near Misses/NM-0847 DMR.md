---
near_miss: "NM-0847"
symbol: "DMR"
contract: "0x850d52061d7c4a1daf8f27f723d18133a99aeb93"
detected_at: "2026-12-15T15:24:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/71=1.08 (need >=2)"
margin_diff: -0.915
margin_diff_pct: -45.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.543
max_drawdown_pct: 0.0
chg_30m_pct: 4.543
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.473
hypothetical_outcome: "WIN"
smart_wallet_count: 21
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0847 DMR

Coin: [[DMR-850deb93]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/71=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +208.57% (need +50..+300), 1h +208.57% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $29,237 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/71=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.543%, max drawdown 0.0%, 30m change 4.543%, first touch neither, hypothetical exit F6_TIME 2.473% → WIN
