---
near_miss: "NM-3341"
symbol: "Pilly"
contract: "0x5efF3e0A01F9aBEdaD76395b3210aB97F7AE0de3"
detected_at: "2026-12-22T00:51:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/69=1.16 (need >=2)"
margin_diff: -0.841
margin_diff_pct: -42.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.238
max_drawdown_pct: 0.0
chg_30m_pct: 7.238
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.114
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3341 Pilly

Coin: [[Pilly-5eff0de3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/69=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $36,374 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/69=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.238%, max drawdown 0.0%, 30m change 7.238%, first touch neither, hypothetical exit F6_TIME 5.114% → WIN
