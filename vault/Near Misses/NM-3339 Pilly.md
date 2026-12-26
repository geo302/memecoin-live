---
near_miss: "NM-3339"
symbol: "Pilly"
contract: "0x471635BeA4D89e53cA9Caf78FDbE4332897ff5b2"
detected_at: "2026-12-22T00:43:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/64=1.34 (need >=2)"
margin_diff: -0.656
margin_diff_pct: -32.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.68
max_drawdown_pct: 0.0
chg_30m_pct: 8.68
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.528
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3339 Pilly

Coin: [[Pilly-4716f5b2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/64=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +249% (need +50..+300), 1h +249% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $41,200 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/64=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.68%, max drawdown 0.0%, 30m change 8.68%, first touch neither, hypothetical exit F6_TIME 6.528% → WIN
