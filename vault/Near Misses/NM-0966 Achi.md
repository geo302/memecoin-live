---
near_miss: "NM-0966"
symbol: "Achi"
contract: "0xC54a16ee9c7abe4204EF8dA61c2D967B5c1b951b"
detected_at: "2026-12-16T01:00:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 97/94=1.03 (need >=2)"
margin_diff: -0.968
margin_diff_pct: -48.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.496
max_drawdown_pct: 0.0
chg_30m_pct: 11.496
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.288
hypothetical_outcome: "WIN"
smart_wallet_count: 37
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0966 Achi

Coin: [[Achi-c54a951b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 97/94=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +157% (need +50..+300), 1h +157% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.19 (need >=0.82)
- [[Rule F3]] PASS: liq $33,925 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 97/94=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.496%, max drawdown 0.0%, 30m change 11.496%, first touch neither, hypothetical exit TIME_30M 9.288% → WIN
