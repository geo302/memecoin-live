---
near_miss: "NM-3249"
symbol: "GOOSE"
contract: "0xb1581A3a4E8c415f0171c0dd880106CC73eBaa01"
detected_at: "2026-12-21T19:27:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 297/216=1.38 (need >=2)"
margin_diff: -0.625
margin_diff_pct: -31.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 293.401
max_drawdown_pct: 0.0
chg_30m_pct: 189.444
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.931
hypothetical_outcome: "WIN"
smart_wallet_count: 40
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3249 GOOSE

Coin: [[GOOSE-b158aa01]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 297/216=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +245% (need +50..+300), 1h +1281% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.00 (need >=0.82)
- [[Rule F3]] PASS: liq $27,533 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 297/216=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 293.401%, max drawdown 0.0%, 30m change 189.444%, first touch TP, hypothetical exit TP 37.931% → WIN
