---
near_miss: "NM-2790"
symbol: "RATBRAIN"
contract: "0x2484420387f47CA9251bfDf44ebF188076fdd842"
detected_at: "2026-12-20T13:16:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 101/91=1.11 (need >=2)"
margin_diff: -0.89
margin_diff_pct: -44.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -8.928
chg_30m_pct: -8.928
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -10.731
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2790 RATBRAIN

Coin: [[RATBRAIN-2484d842]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 101/91=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +265% (need +50..+300), 1h +265% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $44,353 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 101/91=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -8.928%, 30m change -8.928%, first touch neither, hypothetical exit F6_TIME -10.731% → LOSS
