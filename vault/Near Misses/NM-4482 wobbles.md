---
near_miss: "NM-4482"
symbol: "wobbles"
contract: "0xAC3A9533082571AB2C93CC441f36ceD7B423271E"
detected_at: "2026-12-24T21:29:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/43=1.35 (need >=2)"
margin_diff: -0.651
margin_diff_pct: -32.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.638
max_drawdown_pct: -2.38
chg_30m_pct: 21.638
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.229
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4482 wobbles

Coin: [[wobbles-ac3a271e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/43=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +206% (need +50..+300), 1h +206% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $41,273 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/43=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.638%, max drawdown -2.38%, 30m change 21.638%, first touch TP, hypothetical exit TP 19.229% → WIN
