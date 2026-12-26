---
near_miss: "NM-3301"
symbol: "Pilly"
contract: "0xaA091294f632643Aa2039daf85f76842539C75bf"
detected_at: "2026-12-21T22:30:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/65=1.14 (need >=2)"
margin_diff: -0.862
margin_diff_pct: -43.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.979
max_drawdown_pct: 0.0
chg_30m_pct: 21.979
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.563
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3301 Pilly

Coin: [[Pilly-aa0975bf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/65=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $36,947 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/65=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.979%, max drawdown 0.0%, 30m change 21.979%, first touch TP, hypothetical exit TP 19.563% → WIN
