---
near_miss: "NM-3370"
symbol: "Pilly"
contract: "0xB3Afbf578686974138Bb9c9E3570005f569B03D8"
detected_at: "2026-12-22T02:39:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/48=1.35 (need >=2)"
margin_diff: -0.646
margin_diff_pct: -32.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.645
max_drawdown_pct: 0.0
chg_30m_pct: 17.623
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 42.761
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3370 Pilly

Coin: [[Pilly-b3af03d8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/48=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $35,997 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/48=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 45.645%, max drawdown 0.0%, 30m change 17.623%, first touch TP, hypothetical exit TP 42.761% → WIN
