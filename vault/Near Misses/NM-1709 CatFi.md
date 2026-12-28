---
near_miss: "NM-1709"
symbol: "CatFi"
contract: "0xE5f14Ce971BC17CBBc90B291c1422a6849a62Bd2"
detected_at: "2026-12-18T06:10:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/71=1.07 (need >=2)"
margin_diff: -0.93
margin_diff_pct: -46.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.088
max_drawdown_pct: -6.501
chg_30m_pct: 15.088
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.809
hypothetical_outcome: "WIN"
smart_wallet_count: 37
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1709 CatFi

Coin: [[CatFi-e5f12bd2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/71=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +129% (need +50..+300), 1h +129% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $32,912 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/71=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.088%, max drawdown -6.501%, 30m change 15.088%, first touch neither, hypothetical exit TIME_30M 12.809% → WIN
