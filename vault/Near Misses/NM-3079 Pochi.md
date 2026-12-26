---
near_miss: "NM-3079"
symbol: "Pochi"
contract: "0xC11424bFa8CEC0d11f1E44c8Ca1d21fDe99E27aa"
detected_at: "2026-12-21T07:54:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/64=1.08 (need >=2)"
margin_diff: -0.922
margin_diff_pct: -46.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.264
max_drawdown_pct: 0.0
chg_30m_pct: 17.264
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.942
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3079 Pochi

Coin: [[Pochi-c11427aa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/64=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $37,083 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/64=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.264%, max drawdown 0.0%, 30m change 17.264%, first touch neither, hypothetical exit TIME_30M 14.942% → WIN
