---
near_miss: "NM-3489"
symbol: "Grinch"
contract: "0x7A6c025c633f4b9cF0b88434B3b2be9D9b20BC5c"
detected_at: "2026-12-22T09:05:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/67=1.15 (need >=2)"
margin_diff: -0.851
margin_diff_pct: -42.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.027
max_drawdown_pct: 0.0
chg_30m_pct: 18.027
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.69
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3489 Grinch

Coin: [[Grinch-7a6cbc5c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/67=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $38,170 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/67=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.027%, max drawdown 0.0%, 30m change 18.027%, first touch neither, hypothetical exit TIME_30M 15.69% → WIN
