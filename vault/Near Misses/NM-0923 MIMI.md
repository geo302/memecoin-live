---
near_miss: "NM-0923"
symbol: "MIMI"
contract: "0xD7dCcc9355D7f5D8e1dD1Fc215081301de260060"
detected_at: "2026-12-15T21:39:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/64=1.09 (need >=2)"
margin_diff: -0.906
margin_diff_pct: -45.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.436
max_drawdown_pct: 0.0
chg_30m_pct: 14.889
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.614
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0923 MIMI

Coin: [[MIMI-d7dc0060]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/64=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +140% (need +50..+300), 1h +140% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $32,470 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/64=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.436%, max drawdown 0.0%, 30m change 14.889%, first touch neither, hypothetical exit TIME_30M 12.614% → WIN
