---
near_miss: "NM-2840"
symbol: "FROGBOY"
contract: "0xe28DAc338805226fC461389212E6e67E6e9a540A"
detected_at: "2026-12-20T15:16:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/56=1.12 (need >=2)"
margin_diff: -0.875
margin_diff_pct: -43.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.401
max_drawdown_pct: 0.0
chg_30m_pct: 34.401
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.214
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2840 FROGBOY

Coin: [[FROGBOY-e28d540a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/56=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +130% (need +50..+300), 1h +130% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $35,440 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/56=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.401%, max drawdown 0.0%, 30m change 34.401%, first touch TP, hypothetical exit TP 27.214% → WIN
