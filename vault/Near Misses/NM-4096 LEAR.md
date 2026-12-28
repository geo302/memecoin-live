---
near_miss: "NM-4096"
symbol: "LEAR"
contract: "0x2d7D72f73b884287Dc20Dd291143d6729A22B1FB"
detected_at: "2026-12-23T23:56:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 444/278=1.60 (need >=2)"
margin_diff: -0.403
margin_diff_pct: -20.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 87.846
max_drawdown_pct: -5.172
chg_30m_pct: 64.961
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.507
hypothetical_outcome: "WIN"
smart_wallet_count: 53
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4096 LEAR

Coin: [[LEAR-2d7db1fb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 444/278=1.60 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +343% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.70 (need >=0.82)
- [[Rule F3]] PASS: liq $39,280 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 444/278=1.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 87.846%, max drawdown -5.172%, 30m change 64.961%, first touch TP, hypothetical exit TP 24.507% → WIN
