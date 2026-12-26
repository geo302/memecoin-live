---
near_miss: "NM-2549"
symbol: "LAMPORT"
contract: "0x04A3Bb3B7628338c9d771467eFce310fc1Fe2807"
detected_at: "2026-12-20T01:00:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/80=1.16 (need >=2)"
margin_diff: -0.837
margin_diff_pct: -41.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.539
max_drawdown_pct: 0.0
chg_30m_pct: 12.539
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.31
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2549 LAMPORT

Coin: [[LAMPORT-04a32807]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/80=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +234% (need +50..+300), 1h +234% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $42,439 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/80=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.539%, max drawdown 0.0%, 30m change 12.539%, first touch neither, hypothetical exit TIME_30M 10.31% → WIN
