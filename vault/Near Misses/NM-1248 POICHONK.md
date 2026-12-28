---
near_miss: "NM-1248"
symbol: "POICHONK"
contract: "0xD6aaC38AEdA7Fd59914ED9eBCC31360BBb08299B"
detected_at: "2026-12-16T23:33:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/67=1.22 (need >=2)"
margin_diff: -0.776
margin_diff_pct: -38.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.076
max_drawdown_pct: 0.0
chg_30m_pct: 17.076
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.758
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1248 POICHONK

Coin: [[POICHONK-d6aa299b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/67=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $36,061 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/67=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.076%, max drawdown 0.0%, 30m change 17.076%, first touch neither, hypothetical exit TIME_30M 14.758% → WIN
