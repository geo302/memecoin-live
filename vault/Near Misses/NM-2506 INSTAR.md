---
near_miss: "NM-2506"
symbol: "INSTAR"
contract: "0x6744b7830E3F9B71400C39d98f8ac1DF9E8b26B2"
detected_at: "2026-12-19T22:34:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/76=1.07 (need >=2)"
margin_diff: -0.934
margin_diff_pct: -46.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.54
max_drawdown_pct: 0.0
chg_30m_pct: 10.54
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.351
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2506 INSTAR

Coin: [[INSTAR-674426b2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/76=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $37,354 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/76=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.54%, max drawdown 0.0%, 30m change 10.54%, first touch neither, hypothetical exit F6_TIME 8.351% → WIN
