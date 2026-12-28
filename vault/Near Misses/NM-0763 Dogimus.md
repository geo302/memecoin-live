---
near_miss: "NM-0763"
symbol: "Dogimus"
contract: "0xb507351Aec599B70f3750B5B62f1752773526769"
detected_at: "2026-12-15T08:40:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/63=1.13 (need >=2)"
margin_diff: -0.873
margin_diff_pct: -43.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.922
max_drawdown_pct: 0.0
chg_30m_pct: 11.922
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.706
hypothetical_outcome: "WIN"
smart_wallet_count: 32
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0763 Dogimus

Coin: [[Dogimus-b5076769]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/63=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +135% (need +50..+300), 1h +135% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $32,158 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/63=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.922%, max drawdown 0.0%, 30m change 11.922%, first touch neither, hypothetical exit TIME_30M 9.706% → WIN
