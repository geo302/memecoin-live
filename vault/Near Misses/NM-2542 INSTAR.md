---
near_miss: "NM-2542"
symbol: "INSTAR"
contract: "0xb86850e6B84f1478fD26fbC4F4452DEd9A9fd6d1"
detected_at: "2026-12-20T00:40:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/66=1.09 (need >=2)"
margin_diff: -0.909
margin_diff_pct: -45.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.552
max_drawdown_pct: 0.0
chg_30m_pct: 13.552
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.303
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2542 INSTAR

Coin: [[INSTAR-b868d6d1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/66=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $38,724 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/66=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.552%, max drawdown 0.0%, 30m change 13.552%, first touch neither, hypothetical exit TIME_30M 11.303% → WIN
