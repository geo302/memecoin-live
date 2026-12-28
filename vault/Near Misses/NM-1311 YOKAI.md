---
near_miss: "NM-1311"
symbol: "YOKAI"
contract: "0x2659c00Db98EaCF54B174d246b6e76d3700E88d1"
detected_at: "2026-12-17T04:16:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/59=1.07 (need >=2)"
margin_diff: -0.932
margin_diff_pct: -46.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.145
max_drawdown_pct: 0.0
chg_30m_pct: 42.823
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.497
hypothetical_outcome: "WIN"
smart_wallet_count: 14
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1311 YOKAI

Coin: [[YOKAI-265988d1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/59=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +135% (need +50..+300), 1h +135% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $32,379 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/59=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 48.145%, max drawdown 0.0%, 30m change 42.823%, first touch TP, hypothetical exit TP 21.497% → WIN
