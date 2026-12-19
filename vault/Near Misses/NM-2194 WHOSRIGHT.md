---
near_miss: "NM-2194"
symbol: "WHOSRIGHT"
contract: "0x54B4B5880299dfBeabBFec524cf51BC7563ceef4"
detected_at: "2026-12-19T06:59:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 106/66=1.61 (need >=2)"
margin_diff: -0.394
margin_diff_pct: -19.7
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: null
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: null
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "tracking"]
---
# Near miss NM-2194 WHOSRIGHT

Coin: [[WHOSRIGHT-54b4eef4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 106/66=1.61 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +116% (need +50..+300), 1h +860% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.41 (need >=0.82)
- [[Rule F3]] PASS: liq $31,562 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 106/66=1.61 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status tracking, max gain 0.0%, max drawdown 0.0%, 30m change None%, first touch None, hypothetical exit F6_TIME -1.98% → tracking
