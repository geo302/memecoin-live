---
near_miss: "NM-4049"
symbol: "LEAR"
contract: "0x87F534Bd75e19273C0531Cf4d25DDE5ED967b919"
detected_at: "2026-12-23T21:27:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/63=1.27 (need >=2)"
margin_diff: -0.73
margin_diff_pct: -36.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.775
max_drawdown_pct: 0.0
chg_30m_pct: 8.775
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.621
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4049 LEAR

Coin: [[LEAR-87f5b919]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/63=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +250% (need +50..+300), 1h +250% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $43,100 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/63=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.775%, max drawdown 0.0%, 30m change 8.775%, first touch neither, hypothetical exit F6_TIME 6.621% → WIN
