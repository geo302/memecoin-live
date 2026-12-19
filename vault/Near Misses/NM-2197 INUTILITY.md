---
near_miss: "NM-2197"
symbol: "INUTILITY"
contract: "0x5bc949a4972105f0282396b2064936db81ff4b90"
detected_at: "2026-12-19T07:06:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 53/45=1.18 (need >=2)"
margin_diff: -0.822
margin_diff_pct: -41.1
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 3.842
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: null
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.703
hypothetical_outcome: null
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "tracking"]
---
# Near miss NM-2197 INUTILITY

Coin: [[INUTILITY-5bc94b90]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 53/45=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +162.29% (need +50..+300), 1h +162.29% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $29,345 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 53/45=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status tracking, max gain 3.842%, max drawdown 0.0%, 30m change None%, first touch None, hypothetical exit F6_TIME 0.703% → tracking
