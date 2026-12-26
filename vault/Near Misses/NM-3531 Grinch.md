---
near_miss: "NM-3531"
symbol: "Grinch"
contract: "0xA19daDF6dF74f76c9634475C2f7037a5d1E58eEc"
detected_at: "2026-12-22T12:19:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/47=1.32 (need >=2)"
margin_diff: -0.681
margin_diff_pct: -34.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.039
max_drawdown_pct: -2.506
chg_30m_pct: 15.039
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.761
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3531 Grinch

Coin: [[Grinch-a19d8eec]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/47=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $37,094 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/47=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.039%, max drawdown -2.506%, 30m change 15.039%, first touch neither, hypothetical exit TIME_30M 12.761% → WIN
