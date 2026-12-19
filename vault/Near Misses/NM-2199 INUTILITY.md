---
near_miss: "NM-2199"
symbol: "INUTILITY"
contract: "0xF6ba1eE2554578344eCDD5D9cC3A89ac3B3981F8"
detected_at: "2026-12-19T07:10:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/61=1.18 (need >=2)"
margin_diff: -0.82
margin_diff_pct: -41.0
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 54.376
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 34.793
hypothetical_outcome: null
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "tracking"]
---
# Near miss NM-2199 INUTILITY

Coin: [[INUTILITY-f6ba81f8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/61=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $38,279 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/61=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status tracking, max gain 54.376%, max drawdown 0.0%, 30m change None%, first touch TP, hypothetical exit TP 34.793% → tracking
