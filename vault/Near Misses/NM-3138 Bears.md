---
near_miss: "NM-3138"
symbol: "Bears"
contract: "0x59750B47bAc6D765c538C19e08bc6b0d3541672B"
detected_at: "2026-12-21T11:54:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 137/120=1.14 (need >=2)"
margin_diff: -0.858
margin_diff_pct: -42.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.026
max_drawdown_pct: 0.0
chg_30m_pct: 8.801
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 6.647
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3138 Bears

Coin: [[Bears-5975672b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 137/120=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $37,448 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 137/120=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.026%, max drawdown 0.0%, 30m change 8.801%, first touch neither, hypothetical exit TIME_30M 6.647% → WIN
