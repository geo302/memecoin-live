---
near_miss: "NM-1512"
symbol: "Crime"
contract: "0xD206BC3f9Da59bd7825878AF3dbc5124FBE8726e"
detected_at: "2026-12-17T16:10:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/65=1.17 (need >=2)"
margin_diff: -0.831
margin_diff_pct: -41.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.942
max_drawdown_pct: 0.0
chg_30m_pct: 26.942
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.428
hypothetical_outcome: "WIN"
smart_wallet_count: 17
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1512 Crime

Coin: [[Crime-d206726e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/65=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $36,125 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/65=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.942%, max drawdown 0.0%, 30m change 26.942%, first touch TP, hypothetical exit TP 24.428% → WIN
