---
near_miss: "NM-1400"
symbol: "Paul"
contract: "0x77A8cf26051f8A9a56f8688F0299cd27FE376858"
detected_at: "2026-12-17T09:19:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/58=1.14 (need >=2)"
margin_diff: -0.862
margin_diff_pct: -43.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.198
max_drawdown_pct: 0.0
chg_30m_pct: 33.198
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.561
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1400 Paul

Coin: [[Paul-77a86858]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/58=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +172% (need +50..+300), 1h +172% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $35,865 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/58=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.198%, max drawdown 0.0%, 30m change 33.198%, first touch TP, hypothetical exit TP 30.561% → WIN
