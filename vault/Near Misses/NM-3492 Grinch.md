---
near_miss: "NM-3492"
symbol: "Grinch"
contract: "0x650a71595fB4B59ECA8D2De11A229F73D24dBbf7"
detected_at: "2026-12-22T09:14:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/63=1.27 (need >=2)"
margin_diff: -0.73
margin_diff_pct: -36.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.578
max_drawdown_pct: 0.0
chg_30m_pct: 9.578
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.408
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3492 Grinch

Coin: [[Grinch-650abbf7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/63=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +234% (need +50..+300), 1h +234% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $40,465 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/63=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.578%, max drawdown 0.0%, 30m change 9.578%, first touch neither, hypothetical exit F6_TIME 7.408% → WIN
