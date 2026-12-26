---
near_miss: "NM-3898"
symbol: "GAY"
contract: "0xc92878D667804aC412031b5F1e048b18e6933B7D"
detected_at: "2026-12-23T11:39:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/51=1.14 (need >=2)"
margin_diff: -0.863
margin_diff_pct: -43.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.746
max_drawdown_pct: 0.0
chg_30m_pct: 10.38
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.194
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3898 GAY

Coin: [[GAY-c9283b7d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/51=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +142% (need +50..+300), 1h +142% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $35,201 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/51=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.746%, max drawdown 0.0%, 30m change 10.38%, first touch neither, hypothetical exit F6_TIME 8.194% → WIN
