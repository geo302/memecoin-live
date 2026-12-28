---
near_miss: "NM-2072"
symbol: "Santa"
contract: "0x05bdc554a0cFA14f2310D1c50e55ee1FbFAd3F34"
detected_at: "2026-12-19T01:10:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/74=1.19 (need >=2)"
margin_diff: -0.811
margin_diff_pct: -40.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.457
max_drawdown_pct: 0.0
chg_30m_pct: 38.457
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.958
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2072 Santa

Coin: [[Santa-05bd3f34]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/74=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $37,976 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/74=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 38.457%, max drawdown 0.0%, 30m change 38.457%, first touch TP, hypothetical exit TP 27.958% → WIN
