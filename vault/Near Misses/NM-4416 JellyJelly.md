---
near_miss: "NM-4416"
symbol: "JellyJelly"
contract: "0x63993Fc31e5616a91b7Acd3237439D6d0dd7664D"
detected_at: "2026-12-24T17:47:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/50=1.24 (need >=2)"
margin_diff: -0.76
margin_diff_pct: -38.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.345
max_drawdown_pct: 0.0
chg_30m_pct: 14.345
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.081
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4416 JellyJelly

Coin: [[JellyJelly-6399664d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/50=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $36,728 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/50=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.345%, max drawdown 0.0%, 30m change 14.345%, first touch neither, hypothetical exit TIME_30M 12.081% → WIN
