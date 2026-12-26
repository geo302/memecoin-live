---
near_miss: "NM-4806"
symbol: "SLIDE"
contract: "0xA5f024987417C56eF9c8f21C3Eec798389A7ed30"
detected_at: "2026-12-25T18:23:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/66=1.12 (need >=2)"
margin_diff: -0.879
margin_diff_pct: -43.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.607
max_drawdown_pct: 0.0
chg_30m_pct: 42.607
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 39.783
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4806 SLIDE

Coin: [[SLIDE-a5f0ed30]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/66=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.21 (need >=0.82)
- [[Rule F3]] PASS: liq $38,377 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/66=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.607%, max drawdown 0.0%, 30m change 42.607%, first touch TP, hypothetical exit TP 39.783% → WIN
