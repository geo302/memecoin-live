---
near_miss: "NM-3137"
symbol: "Dream"
contract: "0x1272503Aadc635BA29426eC2ddFF8279f01b1D43"
detected_at: "2026-12-21T11:50:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 120/113=1.06 (need >=2)"
margin_diff: -0.938
margin_diff_pct: -46.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 51.302
max_drawdown_pct: 0.0
chg_30m_pct: 51.302
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.187
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3137 Dream

Coin: [[Dream-12721d43]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 120/113=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +134% (need +50..+300), 1h +134% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $34,223 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 120/113=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 51.302%, max drawdown 0.0%, 30m change 51.302%, first touch TP, hypothetical exit TP 22.187% → WIN
