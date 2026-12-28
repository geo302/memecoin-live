---
near_miss: "NM-1234"
symbol: "POICHONK"
contract: "0xcca1494EF96D606f93c8CFbB31Eff31c1F796F97"
detected_at: "2026-12-16T22:33:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/63=1.17 (need >=2)"
margin_diff: -0.825
margin_diff_pct: -41.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.295
max_drawdown_pct: -15.722
chg_30m_pct: 10.295
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.391
hypothetical_outcome: "LOSS"
smart_wallet_count: 32
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1234 POICHONK

Coin: [[POICHONK-cca16f97]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/63=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300), 1h +139% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $32,427 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/63=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.295%, max drawdown -15.722%, 30m change 10.295%, first touch SL, hypothetical exit STOP -17.391% → LOSS
