---
near_miss: "NM-4978"
symbol: "Expand"
contract: "0xFc16a3e42f7e752fEAc3653148b89BfC3350F6ac"
detected_at: "2026-12-26T03:05:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/51=1.47 (need >=2)"
margin_diff: -0.529
margin_diff_pct: -26.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.513
max_drawdown_pct: -17.311
chg_30m_pct: 5.513
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -18.949
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4978 Expand

Coin: [[Expand-fc16f6ac]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/51=1.47 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +251% (need +50..+300), 1h +251% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $44,190 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/51=1.47 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.82 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.513%, max drawdown -17.311%, 30m change 5.513%, first touch SL, hypothetical exit STOP -18.949% → LOSS
