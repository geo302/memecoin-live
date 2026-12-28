---
near_miss: "NM-1235"
symbol: "POICHONK"
contract: "0xc98d9237E395CED99b803DBaF5e8D9F1d8139a28"
detected_at: "2026-12-16T22:37:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/62=1.10 (need >=2)"
margin_diff: -0.903
margin_diff_pct: -45.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -0.079
chg_30m_pct: -0.079
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.058
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1235 POICHONK

Coin: [[POICHONK-c98d9a28]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/62=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +141% (need +50..+300), 1h +141% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $32,541 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/62=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -0.079%, 30m change -0.079%, first touch neither, hypothetical exit F6_TIME -2.058% → LOSS
