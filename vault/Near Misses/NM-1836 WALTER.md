---
near_miss: "NM-1836"
symbol: "WALTER"
contract: "0xe328FE09940e1fb4B240EAEed2F321E568139321"
detected_at: "2026-12-18T13:24:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/74=1.07 (need >=2)"
margin_diff: -0.932
margin_diff_pct: -46.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.291
max_drawdown_pct: 0.0
chg_30m_pct: 4.459
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 2.39
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1836 WALTER

Coin: [[WALTER-e3289321]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/74=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +206% (need +50..+300), 1h +206% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $39,550 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/74=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.291%, max drawdown 0.0%, 30m change 4.459%, first touch neither, hypothetical exit TIME_30M 2.39% → WIN
