---
near_miss: "NM-2407"
symbol: "rovers"
contract: "0xc92fA149Dd64D10fb4A699Aee86517423cdF571C"
detected_at: "2026-12-19T17:34:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/65=1.18 (need >=2)"
margin_diff: -0.815
margin_diff_pct: -40.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 56.388
max_drawdown_pct: 0.0
chg_30m_pct: 56.388
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.009
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2407 rovers

Coin: [[rovers-c92f571c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/65=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300), 1h +139% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $36,276 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/65=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 56.388%, max drawdown 0.0%, 30m change 56.388%, first touch TP, hypothetical exit TP 19.009% → WIN
