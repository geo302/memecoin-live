---
near_miss: "NM-2451"
symbol: "INSTAR"
contract: "0xC9DD35De362d3824DAa3951AFc9Dbf0Cb60e7D9d"
detected_at: "2026-12-19T19:45:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/70=1.16 (need >=2)"
margin_diff: -0.843
margin_diff_pct: -42.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.003
max_drawdown_pct: -5.425
chg_30m_pct: 5.003
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.924
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2451 INSTAR

Coin: [[INSTAR-c9dd7d9d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/70=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $39,513 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/70=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.003%, max drawdown -5.425%, 30m change 5.003%, first touch neither, hypothetical exit F6_TIME 2.924% → WIN
