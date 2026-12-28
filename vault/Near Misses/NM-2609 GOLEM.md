---
near_miss: "NM-2609"
symbol: "GOLEM"
contract: "0x05bca96781461c261C32855f824dA262969D8501"
detected_at: "2026-12-20T03:55:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 121/99=1.22 (need >=2)"
margin_diff: -0.778
margin_diff_pct: -38.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.277
max_drawdown_pct: 0.0
chg_30m_pct: 4.277
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.212
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2609 GOLEM

Coin: [[GOLEM-05bc8501]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 121/99=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +273% (need +50..+300), 1h +985% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.67 (need >=0.82)
- [[Rule F3]] PASS: liq $33,231 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 121/99=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.277%, max drawdown 0.0%, 30m change 4.277%, first touch neither, hypothetical exit F6_TIME 2.212% → WIN
