---
near_miss: "NM-0568"
symbol: "ZKOIN"
contract: "0xC33eE725c3Bf80a69A2B53578BC8B1385Dc737c7"
detected_at: "2026-12-13T02:11:25-05:00"
failed_check: "F1"
failed_detail: "5m +468% (need +50..+300), 1h +468% (need <= +3500)"
margin_diff: 168.0
margin_diff_pct: 56.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.58
max_drawdown_pct: 0.0
chg_30m_pct: 13.58
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.331
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0568 ZKOIN

Coin: [[ZKOIN-c33e37c7]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +468% (need +50..+300), 1h +468% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +468% (need +50..+300), 1h +468% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $23,042 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 53/26=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.93 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.58%, max drawdown 0.0%, 30m change 13.58%, first touch neither, hypothetical exit TIME_30M 11.331% → WIN
