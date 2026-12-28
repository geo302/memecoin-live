---
near_miss: "NM-4219"
symbol: "Giftmas"
contract: "0x57970285f0Dc26c33E2cAd9e5cDD183DBeDB7C1f"
detected_at: "2026-12-24T06:33:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/49=1.41 (need >=2)"
margin_diff: -0.592
margin_diff_pct: -29.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.717
max_drawdown_pct: 0.0
chg_30m_pct: 22.717
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.287
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4219 Giftmas

Coin: [[Giftmas-57977c1f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/49=1.41 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $40,596 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/49=1.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.73 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.717%, max drawdown 0.0%, 30m change 22.717%, first touch TP, hypothetical exit TP 20.287% → WIN
