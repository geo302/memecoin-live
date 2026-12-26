---
near_miss: "NM-2992"
symbol: "RAKUGAKI"
contract: "0x86B33edC6323bbEa7Be40E42e6eC98daF14Aee49"
detected_at: "2026-12-21T01:06:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/58=1.21 (need >=2)"
margin_diff: -0.793
margin_diff_pct: -39.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.93
max_drawdown_pct: 0.0
chg_30m_pct: 8.93
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.773
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2992 RAKUGAKI

Coin: [[RAKUGAKI-86b3ee49]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/58=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $38,556 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/58=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.93%, max drawdown 0.0%, 30m change 8.93%, first touch neither, hypothetical exit F6_TIME 6.773% → WIN
