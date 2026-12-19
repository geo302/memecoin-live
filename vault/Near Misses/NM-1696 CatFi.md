---
near_miss: "NM-1696"
symbol: "CatFi"
contract: "0xC595C55B8E6864dEf51a4603508A6C2DEb5554B3"
detected_at: "2026-12-18T05:12:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/57=1.21 (need >=2)"
margin_diff: -0.789
margin_diff_pct: -39.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.448
max_drawdown_pct: 0.0
chg_30m_pct: 22.448
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.023
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1696 CatFi

Coin: [[CatFi-c59554b3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/57=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $34,990 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/57=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.448%, max drawdown 0.0%, 30m change 22.448%, first touch TP, hypothetical exit TP 20.023% → WIN
