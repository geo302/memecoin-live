---
near_miss: "NM-5062"
symbol: "DEX"
contract: "0xd7Eab4526d5736D26409942eE0e26eA43C72b5A2"
detected_at: "2026-12-26T08:03:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/70=1.31 (need >=2)"
margin_diff: -0.686
margin_diff_pct: -34.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.782
max_drawdown_pct: 0.0
chg_30m_pct: 6.973
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.854
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5062 DEX

Coin: [[DEX-d7eab5a2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/70=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +283% (need +50..+300), 1h +283% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $46,379 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/70=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.782%, max drawdown 0.0%, 30m change 6.973%, first touch neither, hypothetical exit F6_TIME 4.854% → WIN
