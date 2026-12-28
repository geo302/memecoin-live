---
near_miss: "NM-4320"
symbol: "Jesus"
contract: "0x0803f095C1Db87ae5dEaa7FaE68a3f98E842719b"
detected_at: "2026-12-24T12:24:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/62=1.19 (need >=2)"
margin_diff: -0.806
margin_diff_pct: -40.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.134
max_drawdown_pct: 0.0
chg_30m_pct: 18.259
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.616
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4320 Jesus

Coin: [[Jesus-0803719b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/62=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $41,074 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/62=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.134%, max drawdown 0.0%, 30m change 18.259%, first touch TP, hypothetical exit TP 24.616% → WIN
