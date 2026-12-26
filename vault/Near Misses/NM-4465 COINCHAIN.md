---
near_miss: "NM-4465"
symbol: "COINCHAIN"
contract: "0x8672cFF71aF4a375011133977eD28b6801a0aB7F"
detected_at: "2026-12-24T20:33:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/68=1.21 (need >=2)"
margin_diff: -0.794
margin_diff_pct: -39.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.964
max_drawdown_pct: 0.0
chg_30m_pct: 10.387
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 8.201
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4465 COINCHAIN

Coin: [[COINCHAIN-8672ab7f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/68=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +195% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $40,364 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/68=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.964%, max drawdown 0.0%, 30m change 10.387%, first touch neither, hypothetical exit TIME_30M 8.201% → WIN
