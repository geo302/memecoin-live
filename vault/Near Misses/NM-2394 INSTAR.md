---
near_miss: "NM-2394"
symbol: "INSTAR"
contract: "0x5Ff8d785C229e9dACF28d041d3Df515b0306f169"
detected_at: "2026-12-19T16:49:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/45=1.36 (need >=2)"
margin_diff: -0.644
margin_diff_pct: -32.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 67.33
max_drawdown_pct: 0.0
chg_30m_pct: 67.33
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 59.442
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2394 INSTAR

Coin: [[INSTAR-5ff8f169]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/45=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $37,027 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/45=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.57 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 67.33%, max drawdown 0.0%, 30m change 67.33%, first touch TP, hypothetical exit TP 59.442% → WIN
