---
near_miss: "NM-2822"
symbol: "Asteroid"
contract: "0x740485a1441BcCe8f865C5c9E1807e24d14e2d84"
detected_at: "2026-12-20T14:42:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/62=1.18 (need >=2)"
margin_diff: -0.823
margin_diff_pct: -41.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.604
max_drawdown_pct: 0.0
chg_30m_pct: 20.604
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.215
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2822 Asteroid

Coin: [[Asteroid-74042d84]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/62=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $37,766 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/62=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.604%, max drawdown 0.0%, 30m change 20.604%, first touch neither, hypothetical exit TIME_30M 18.215% → WIN
