---
near_miss: "NM-5300"
symbol: "organoid"
contract: "0x9b02120f06081738d9E1F7cCDB89B2966aC82821"
detected_at: "2026-12-26T21:14:28-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.51 (need >=0.82)"
margin_diff: -0.314
margin_diff_pct: -38.29
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 126.238
max_drawdown_pct: 0.0
chg_30m_pct: 126.238
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 116.824
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5300 organoid

Coin: [[organoid-9b022821]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.51 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +105% (need +50..+300), 1h +105% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.51 (need >=0.82)
- [[Rule F3]] PASS: liq $33,936 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 51/21=2.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 126.238%, max drawdown 0.0%, 30m change 126.238%, first touch TP, hypothetical exit TP 116.824% → WIN
