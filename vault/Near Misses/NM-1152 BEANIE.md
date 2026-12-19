---
near_miss: "NM-1152"
symbol: "BEANIE"
contract: "0xd1758b7E6DB19BDe9cEE5b1f9C73Af32E0Fe05bB"
detected_at: "2026-12-16T16:10:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/54=1.37 (need >=2)"
margin_diff: -0.63
margin_diff_pct: -31.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.454
max_drawdown_pct: 0.0
chg_30m_pct: 14.833
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.559
hypothetical_outcome: "WIN"
smart_wallet_count: 11
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1152 BEANIE

Coin: [[BEANIE-d17505bb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/54=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $34,187 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/54=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.454%, max drawdown 0.0%, 30m change 14.833%, first touch neither, hypothetical exit TIME_30M 12.559% → WIN
