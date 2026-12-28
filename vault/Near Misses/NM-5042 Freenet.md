---
near_miss: "NM-5042"
symbol: "Freenet"
contract: "0x7bcC0d89A5f6FF6E1faBCebcBAA01DC8Dec16aD6"
detected_at: "2026-12-26T06:46:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 106/74=1.43 (need >=2)"
margin_diff: -0.568
margin_diff_pct: -28.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.887
max_drawdown_pct: 0.0
chg_30m_pct: 15.693
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.402
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5042 Freenet

Coin: [[Freenet-7bcc6ad6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 106/74=1.43 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +213% (need +50..+300), 1h +213% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.25 (need >=0.82)
- [[Rule F3]] PASS: liq $41,818 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 106/74=1.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.887%, max drawdown 0.0%, 30m change 15.693%, first touch neither, hypothetical exit TIME_30M 13.402% → WIN
