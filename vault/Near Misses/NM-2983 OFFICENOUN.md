---
near_miss: "NM-2983"
symbol: "OFFICENOUN"
contract: "0xe6C1A6c7daB8b94E2AA0db25d24213D2a7850067"
detected_at: "2026-12-21T00:23:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/63=1.21 (need >=2)"
margin_diff: -0.794
margin_diff_pct: -39.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.095
max_drawdown_pct: 0.0
chg_30m_pct: 26.095
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.598
hypothetical_outcome: "WIN"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2983 OFFICENOUN

Coin: [[OFFICENOUN-e6c10067]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/63=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $38,057 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/63=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.095%, max drawdown 0.0%, 30m change 26.095%, first touch TP, hypothetical exit TP 23.598% → WIN
