---
near_miss: "NM-1241"
symbol: "POICHONK"
contract: "0xc8C12a62B64cFb46B1ede1D7DfCF5FDA2F7e9667"
detected_at: "2026-12-16T22:57:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/73=1.10 (need >=2)"
margin_diff: -0.904
margin_diff_pct: -45.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.58
max_drawdown_pct: 0.0
chg_30m_pct: 9.58
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.41
hypothetical_outcome: "WIN"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1241 POICHONK

Coin: [[POICHONK-c8c19667]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/73=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $33,768 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/73=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.58%, max drawdown 0.0%, 30m change 9.58%, first touch neither, hypothetical exit F6_TIME 7.41% → WIN
