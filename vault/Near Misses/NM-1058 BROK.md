---
near_miss: "NM-1058"
symbol: "BROK"
contract: "0x5EbE13D5ee12A53277Ad8c12122B8c48945DBba9"
detected_at: "2026-12-16T08:40:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/69=1.32 (need >=2)"
margin_diff: -0.681
margin_diff_pct: -34.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.017
max_drawdown_pct: 0.0
chg_30m_pct: 14.017
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.759
hypothetical_outcome: "WIN"
smart_wallet_count: 20
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1058 BROK

Coin: [[BROK-5ebebba9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/69=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $34,387 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/69=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.74 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.017%, max drawdown 0.0%, 30m change 14.017%, first touch neither, hypothetical exit TIME_30M 11.759% → WIN
