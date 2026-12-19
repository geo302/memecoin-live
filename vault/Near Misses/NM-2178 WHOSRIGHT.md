---
near_miss: "NM-2178"
symbol: "WHOSRIGHT"
contract: "0x0b400899E253b89B3E5Cc5b0887ad9BA4B4e85c8"
detected_at: "2026-12-19T06:13:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/68=1.18 (need >=2)"
margin_diff: -0.824
margin_diff_pct: -41.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.254
max_drawdown_pct: 0.0
chg_30m_pct: 3.254
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.21
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2178 WHOSRIGHT

Coin: [[WHOSRIGHT-0b4085c8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/68=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +244% (need +50..+300), 1h +244% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $43,715 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/68=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.254%, max drawdown 0.0%, 30m change 3.254%, first touch neither, hypothetical exit F6_TIME 1.21% → WIN
