---
near_miss: "NM-1688"
symbol: "CatFi"
contract: "0x498F5a98260358769C6781e8dFA0429BaB9487B5"
detected_at: "2026-12-18T04:30:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/67=1.21 (need >=2)"
margin_diff: -0.791
margin_diff_pct: -39.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.366
max_drawdown_pct: -0.186
chg_30m_pct: 2.11
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.089
hypothetical_outcome: "WIN"
smart_wallet_count: 41
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1688 CatFi

Coin: [[CatFi-498f87b5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/67=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +199% (need +50..+300), 1h +199% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $37,271 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/67=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.366%, max drawdown -0.186%, 30m change 2.11%, first touch neither, hypothetical exit F6_TIME 0.089% → WIN
