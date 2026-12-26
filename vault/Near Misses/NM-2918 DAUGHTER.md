---
near_miss: "NM-2918"
symbol: "DAUGHTER"
contract: "0xD9D7536b055AF0fBE66a845f4F238cF63c0033db"
detected_at: "2026-12-20T19:43:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/68=1.21 (need >=2)"
margin_diff: -0.794
margin_diff_pct: -39.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.556
max_drawdown_pct: 0.0
chg_30m_pct: 6.434
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.326
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2918 DAUGHTER

Coin: [[DAUGHTER-d9d733db]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/68=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $38,721 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/68=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.556%, max drawdown 0.0%, 30m change 6.434%, first touch neither, hypothetical exit F6_TIME 4.326% → WIN
