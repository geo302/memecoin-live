---
near_miss: "NM-2067"
symbol: "Santa"
contract: "0x140141f5Ce6Cf970Ae620B58697c3B96f9D744eE"
detected_at: "2026-12-19T00:57:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/61=1.08 (need >=2)"
margin_diff: -0.918
margin_diff_pct: -45.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.314
max_drawdown_pct: 0.0
chg_30m_pct: 10.314
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.129
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2067 Santa

Coin: [[Santa-140144ee]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/61=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +144% (need +50..+300), 1h +144% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $36,780 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/61=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.314%, max drawdown 0.0%, 30m change 10.314%, first touch neither, hypothetical exit F6_TIME 8.129% → WIN
