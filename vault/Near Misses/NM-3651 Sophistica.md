---
near_miss: "NM-3651"
symbol: "Sophistica"
contract: "0x43beBCCB01D55A149894a15DBf2BF6b0E951c1d5"
detected_at: "2026-12-22T20:04:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/86=0.98 (need >=2)"
margin_diff: -1.023
margin_diff_pct: -51.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -0.062
chg_30m_pct: -0.062
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.041
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3651 Sophistica

Coin: [[Sophistica-43bec1d5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/86=0.98 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $38,518 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/86=0.98 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -0.062%, 30m change -0.062%, first touch neither, hypothetical exit F6_TIME -2.041% → LOSS
