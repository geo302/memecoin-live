---
near_miss: "NM-2177"
symbol: "WHOSRIGHT"
contract: "0x492F9F7B79dCBf88B2D71bc5F66f9e68d5012DE6"
detected_at: "2026-12-19T06:10:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/67=1.24 (need >=2)"
margin_diff: -0.761
margin_diff_pct: -38.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.521
max_drawdown_pct: -6.424
chg_30m_pct: 25.521
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.035
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2177 WHOSRIGHT

Coin: [[WHOSRIGHT-492f2de6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/67=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +194% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $40,389 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/67=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.521%, max drawdown -6.424%, 30m change 25.521%, first touch TP, hypothetical exit TP 23.035% → WIN
