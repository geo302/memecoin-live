---
near_miss: "NM-1164"
symbol: "Steve"
contract: "0x540aB3CdF1a153206a03670020e377975B46E0F7"
detected_at: "2026-12-16T17:04:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/74=1.09 (need >=2)"
margin_diff: -0.905
margin_diff_pct: -45.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.269
max_drawdown_pct: 0.0
chg_30m_pct: 7.269
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.145
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1164 Steve

Coin: [[Steve-540ae0f7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/74=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +190% (need +50..+300), 1h +190% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $34,612 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/74=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.269%, max drawdown 0.0%, 30m change 7.269%, first touch neither, hypothetical exit F6_TIME 5.145% → WIN
