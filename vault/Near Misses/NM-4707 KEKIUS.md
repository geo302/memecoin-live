---
near_miss: "NM-4707"
symbol: "KEKIUS"
contract: "0xA8893225629b02295fB205cB3477299189C91B7e"
detected_at: "2026-12-25T11:19:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/54=1.20 (need >=2)"
margin_diff: -0.796
margin_diff_pct: -39.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.81
max_drawdown_pct: 0.0
chg_30m_pct: 45.255
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 44.883
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4707 KEKIUS

Coin: [[KEKIUS-a8891b7e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/54=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +131% (need +50..+300), 1h +131% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $36,046 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/54=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 47.81%, max drawdown 0.0%, 30m change 45.255%, first touch TP, hypothetical exit TP 44.883% → WIN
