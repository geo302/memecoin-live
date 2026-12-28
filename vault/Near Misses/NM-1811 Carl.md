---
near_miss: "NM-1811"
symbol: "Carl"
contract: "0xbE5C2bA5649da6f3AD0EE753cebEdd19dedB2a39"
detected_at: "2026-12-18T12:17:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/53=1.72 (need >=2)"
margin_diff: -0.283
margin_diff_pct: -14.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.871
chg_30m_pct: -3.871
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.775
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1811 Carl

Coin: [[Carl-be5c2a39]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/53=1.72 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +589% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.45 (need >=0.82)
- [[Rule F3]] PASS: liq $25,442 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/53=1.72 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.88 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.871%, 30m change -3.871%, first touch neither, hypothetical exit F6_TIME -5.775% → LOSS
