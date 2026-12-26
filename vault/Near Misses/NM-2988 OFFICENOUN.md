---
near_miss: "NM-2988"
symbol: "OFFICENOUN"
contract: "0x74c8052492b4AA6B072DeC91e901409D72905B62"
detected_at: "2026-12-21T00:45:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/94=1.01 (need >=2)"
margin_diff: -0.989
margin_diff_pct: -49.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.067
max_drawdown_pct: 0.0
chg_30m_pct: 5.067
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.986
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2988 OFFICENOUN

Coin: [[OFFICENOUN-74c85b62]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/94=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +203% (need +50..+300), 1h +203% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $39,464 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/94=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.067%, max drawdown 0.0%, 30m change 5.067%, first touch neither, hypothetical exit F6_TIME 2.986% → WIN
