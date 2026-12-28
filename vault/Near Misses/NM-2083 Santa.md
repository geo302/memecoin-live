---
near_miss: "NM-2083"
symbol: "Santa"
contract: "0x736835Ea3F1D260BD2A2550CfAAb85d327dC095D"
detected_at: "2026-12-19T01:41:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 99/91=1.09 (need >=2)"
margin_diff: -0.912
margin_diff_pct: -45.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -5.988
chg_30m_pct: -5.988
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -7.849
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2083 Santa

Coin: [[Santa-7368095d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 99/91=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +261% (need +50..+300), 1h +261% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $44,775 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 99/91=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -5.988%, 30m change -5.988%, first touch neither, hypothetical exit F6_TIME -7.849% → LOSS
