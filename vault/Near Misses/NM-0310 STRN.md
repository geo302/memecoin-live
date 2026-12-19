---
near_miss: "NM-0310"
symbol: "STRN"
contract: "0x7b6Bd49f9c4D950247C112a5E92ffcEF510EfB07"
detected_at: "2026-12-09T05:23:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 224/152=1.47 (need >=2)"
margin_diff: -0.526
margin_diff_pct: -26.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.923
max_drawdown_pct: -28.592
chg_30m_pct: 21.345
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -6.334
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0310 STRN

Coin: [[STRN-7b6bfb07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 224/152=1.47 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +58.37% (need +50..+300), 1h +286% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.29 (need >=0.82)
- [[Rule F3]] PASS: liq $42,359 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 224/152=1.47 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.923%, max drawdown -28.592%, 30m change 21.345%, first touch SL, hypothetical exit BREAKEVEN -6.334% → LOSS
