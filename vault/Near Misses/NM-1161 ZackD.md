---
near_miss: "NM-1161"
symbol: "ZackD"
contract: "0x7F24fCAf648Bd29096CCcDBf1B17520fF7Eb1fe2"
detected_at: "2026-12-16T16:50:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/67=1.07 (need >=2)"
margin_diff: -0.925
margin_diff_pct: -46.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.649
max_drawdown_pct: 0.0
chg_30m_pct: 34.649
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.401
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1161 ZackD

Coin: [[ZackD-7f241fe2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/67=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +149% (need +50..+300), 1h +149% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $32,079 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/67=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.649%, max drawdown 0.0%, 30m change 34.649%, first touch TP, hypothetical exit TP 24.401% → WIN
