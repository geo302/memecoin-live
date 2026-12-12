---
near_miss: "NM-0358"
symbol: "Downyahu"
contract: "0xff9c92063Dab4904d3bd668967FaAd2441098FdC"
detected_at: "2026-12-10T01:57:14-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.212
margin_diff_pct: -25.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.554
max_drawdown_pct: 0.0
chg_30m_pct: 6.554
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.444
hypothetical_outcome: "WIN"
smart_wallet_count: 41
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0358 Downyahu

Coin: [[Downyahu-ff9c8fdc]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +238% (need +50..+300), 1h +238% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $21,935 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 85/41=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.554%, max drawdown 0.0%, 30m change 6.554%, first touch neither, hypothetical exit F6_TIME 4.444% → WIN
