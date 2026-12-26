---
near_miss: "NM-2233"
symbol: "INUTILITY"
contract: "0xC2A228145008C1c2C273E1481cec3d1a54e11BD6"
detected_at: "2026-12-19T08:44:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/77=1.17 (need >=2)"
margin_diff: -0.831
margin_diff_pct: -41.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.733
max_drawdown_pct: 0.0
chg_30m_pct: 11.733
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.52
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2233 INUTILITY

Coin: [[INUTILITY-c2a21bd6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/77=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.17 (need >=0.82)
- [[Rule F3]] PASS: liq $39,276 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/77=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.733%, max drawdown 0.0%, 30m change 11.733%, first touch neither, hypothetical exit TIME_30M 9.52% → WIN
