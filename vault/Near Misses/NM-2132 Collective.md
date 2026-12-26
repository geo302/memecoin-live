---
near_miss: "NM-2132"
symbol: "Collective"
contract: "0x47DF8aE5566f95fB599E00499D79C82C0afEbD66"
detected_at: "2026-12-19T04:07:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/57=1.19 (need >=2)"
margin_diff: -0.807
margin_diff_pct: -40.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.65
max_drawdown_pct: 0.0
chg_30m_pct: 10.65
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.459
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2132 Collective

Coin: [[Collective-47dfbd66]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/57=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $39,025 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/57=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.65%, max drawdown 0.0%, 30m change 10.65%, first touch neither, hypothetical exit F6_TIME 8.459% → WIN
