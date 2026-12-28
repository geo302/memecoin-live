---
near_miss: "NM-4350"
symbol: "bankrupt"
contract: "0xEc655dB5F9aDdf08f6B16E31115C240651f45804"
detected_at: "2026-12-24T14:10:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/65=1.25 (need >=2)"
margin_diff: -0.754
margin_diff_pct: -37.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.395
max_drawdown_pct: 0.0
chg_30m_pct: 10.467
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.972
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4350 bankrupt

Coin: [[bankrupt-ec655804]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/65=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +255% (need +50..+300), 1h +255% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $43,621 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/65=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.395%, max drawdown 0.0%, 30m change 10.467%, first touch TP, hypothetical exit TP 19.972% → WIN
