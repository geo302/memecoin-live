---
near_miss: "NM-2329"
symbol: "SixM"
contract: "0xae57D4a7348C9437CA070Cb228Acd88e52ED0dc9"
detected_at: "2026-12-19T13:30:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/75=1.23 (need >=2)"
margin_diff: -0.773
margin_diff_pct: -38.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -13.918
chg_30m_pct: -13.918
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.623
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2329 SixM

Coin: [[SixM-ae570dc9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/75=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +263% (need +50..+300), 1h +263% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $44,065 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/75=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -13.918%, 30m change -13.918%, first touch SL, hypothetical exit STOP -15.623% → LOSS
