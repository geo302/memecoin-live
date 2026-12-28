---
near_miss: "NM-4456"
symbol: "Christmas"
contract: "0x3382B39e5350cDc7C2c8143397533428be57a310"
detected_at: "2026-12-24T20:06:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/49=1.41 (need >=2)"
margin_diff: -0.592
margin_diff_pct: -29.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.971
max_drawdown_pct: 0.0
chg_30m_pct: 11.971
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.754
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4456 Christmas

Coin: [[Christmas-3382a310]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/49=1.41 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +235% (need +50..+300), 1h +235% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $42,983 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/49=1.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.971%, max drawdown 0.0%, 30m change 11.971%, first touch neither, hypothetical exit TIME_30M 9.754% → WIN
