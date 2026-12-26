---
near_miss: "NM-1605"
symbol: "HAMI"
contract: "0x80E92EB110222CAB756A42ceF6d3f2D5164d7FDe"
detected_at: "2026-12-17T22:00:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/71=1.07 (need >=2)"
margin_diff: -0.93
margin_diff_pct: -46.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.587
max_drawdown_pct: 0.0
chg_30m_pct: 6.39
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 4.284
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1605 HAMI

Coin: [[HAMI-80e97fde]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/71=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $34,904 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/71=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.587%, max drawdown 0.0%, 30m change 6.39%, first touch neither, hypothetical exit TIME_30M 4.284% → WIN
