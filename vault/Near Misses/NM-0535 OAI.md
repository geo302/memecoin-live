---
near_miss: "NM-0535"
symbol: "OAI"
contract: "0xB6172ba9823864Cd97cC8f6BBe49cD67a49A20db"
detected_at: "2026-12-12T21:06:03-05:00"
failed_check: "F1"
failed_detail: "5m +440% (need +50..+300), 1h +440% (need <= +3500)"
margin_diff: 140.0
margin_diff_pct: 46.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.514
max_drawdown_pct: 0.0
chg_30m_pct: 19.514
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.147
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0535 OAI

Coin: [[OAI-b61720db]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +440% (need +50..+300), 1h +440% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +440% (need +50..+300), 1h +440% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $22,137 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 58/27=2.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.514%, max drawdown 0.0%, 30m change 19.514%, first touch neither, hypothetical exit TIME_30M 17.147% → WIN
