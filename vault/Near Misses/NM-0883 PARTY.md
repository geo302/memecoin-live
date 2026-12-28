---
near_miss: "NM-0883"
symbol: "PARTY"
contract: "0x8333ce6B34f93185B656519CE88C235e5C8AC2D4"
detected_at: "2026-12-15T18:22:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/67=1.12 (need >=2)"
margin_diff: -0.881
margin_diff_pct: -44.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.771
max_drawdown_pct: 0.0
chg_30m_pct: 7.771
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.636
hypothetical_outcome: "WIN"
smart_wallet_count: 2
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0883 PARTY

Coin: [[PARTY-8333c2d4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/67=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $33,861 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/67=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.771%, max drawdown 0.0%, 30m change 7.771%, first touch neither, hypothetical exit F6_TIME 5.636% → WIN
