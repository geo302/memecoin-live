---
near_miss: "NM-1711"
symbol: "CatFi"
contract: "0xD96525b18926C9952065f181FB4E8d81AbFb90Da"
detected_at: "2026-12-18T06:19:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/67=1.24 (need >=2)"
margin_diff: -0.761
margin_diff_pct: -38.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.965
max_drawdown_pct: -1.07
chg_30m_pct: 11.965
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.748
hypothetical_outcome: "WIN"
smart_wallet_count: 8
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1711 CatFi

Coin: [[CatFi-d96590da]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/67=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $36,014 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/67=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.965%, max drawdown -1.07%, 30m change 11.965%, first touch neither, hypothetical exit TIME_30M 9.748% → WIN
