---
near_miss: "NM-4031"
symbol: "BRO"
contract: "0xa9fbBAfa91eF80612a59793335BdA636f2e84e39"
detected_at: "2026-12-23T20:14:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/69=0.99 (need >=2)"
margin_diff: -1.014
margin_diff_pct: -50.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 62.32
max_drawdown_pct: 0.0
chg_30m_pct: 56.054
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.832
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4031 BRO

Coin: [[BRO-a9fb4e39]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/69=0.99 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +106% (need +50..+300), 1h +106% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $32,968 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/69=0.99 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 62.32%, max drawdown 0.0%, 30m change 56.054%, first touch TP, hypothetical exit TP 23.832% → WIN
