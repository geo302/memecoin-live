---
near_miss: "NM-2375"
symbol: "INSTAR"
contract: "0x2c6BEe4221DB865C6bDA0cc39B48c622DCd818C0"
detected_at: "2026-12-19T15:52:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 101/102=0.99 (need >=2)"
margin_diff: -1.01
margin_diff_pct: -50.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.22
max_drawdown_pct: 0.0
chg_30m_pct: 3.22
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.176
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2375 INSTAR

Coin: [[INSTAR-2c6b18c0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 101/102=0.99 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.37 (need >=0.82)
- [[Rule F3]] PASS: liq $39,559 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 101/102=0.99 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.22%, max drawdown 0.0%, 30m change 3.22%, first touch neither, hypothetical exit F6_TIME 1.176% → WIN
