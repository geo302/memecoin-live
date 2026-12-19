---
near_miss: "NM-2191"
symbol: "WHOSRIGHT"
contract: "0x1781d40A014C3BbAa22147cefC78d9c1Cee60532"
detected_at: "2026-12-19T06:46:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/64=1.09 (need >=2)"
margin_diff: -0.906
margin_diff_pct: -45.3
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 25.898
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.405
hypothetical_outcome: null
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "tracking"]
---
# Near miss NM-2191 WHOSRIGHT

Coin: [[WHOSRIGHT-17810532]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/64=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +127% (need +50..+300), 1h +127% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $35,493 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/64=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status tracking, max gain 25.898%, max drawdown 0.0%, 30m change None%, first touch TP, hypothetical exit TP 23.405% → tracking
