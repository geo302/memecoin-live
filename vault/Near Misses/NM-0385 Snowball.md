---
near_miss: "NM-0385"
symbol: "Snowball"
contract: "0x447A42521d77Ca0bEc4d35FE4551F4d1bfcd6910"
detected_at: "2026-12-10T07:17:19-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.63 (need >=0.82)"
margin_diff: -0.193
margin_diff_pct: -23.54
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1227730669.231
max_drawdown_pct: -0.385
chg_30m_pct: -0.385
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 1203419168.85
hypothetical_outcome: "WIN"
smart_wallet_count: 49
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0385 Snowball

Coin: [[Snowball-447a6910]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.63 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +140% (need +50..+300), 1h +252% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.63 (need >=0.82)
- [[Rule F3]] PASS: liq $22,189 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 95/46=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1227730669.231%, max drawdown -0.385%, 30m change -0.385%, first touch TP, hypothetical exit TP 1203419168.85% → WIN
