---
near_miss: "NM-3953"
symbol: "Ollie"
contract: "0xD9Dc08615BAA5C2795119123b09dbD22E8e84D28"
detected_at: "2026-12-23T15:13:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/59=1.29 (need >=2)"
margin_diff: -0.712
margin_diff_pct: -35.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.6
max_drawdown_pct: 0.0
chg_30m_pct: 23.6
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.152
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3953 Ollie

Coin: [[Ollie-d9dc4d28]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/59=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +194% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $39,112 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/59=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.6%, max drawdown 0.0%, 30m change 23.6%, first touch TP, hypothetical exit TP 21.152% → WIN
