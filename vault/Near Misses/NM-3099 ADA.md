---
near_miss: "NM-3099"
symbol: "ADA"
contract: "0xB7887f92827fb0cd76BEAec973F2223916d0cFeC"
detected_at: "2026-12-21T09:30:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/80=1.14 (need >=2)"
margin_diff: -0.863
margin_diff_pct: -43.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.37
chg_30m_pct: -3.37
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.284
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3099 ADA

Coin: [[ADA-b788cfec]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/80=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $39,181 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/80=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.37%, 30m change -3.37%, first touch neither, hypothetical exit F6_TIME -5.284% → LOSS
