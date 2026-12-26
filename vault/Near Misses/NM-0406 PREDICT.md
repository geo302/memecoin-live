---
near_miss: "NM-0406"
symbol: "PREDICT"
contract: "0x6141eA307227b7d09F4EB98111cc8A201ef53061"
detected_at: "2026-12-11T01:55:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 105/66=1.59 (need >=2)"
margin_diff: -0.409
margin_diff_pct: -20.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.846
max_drawdown_pct: -36.029
chg_30m_pct: 2.308
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: 0.753
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0406 PREDICT

Coin: [[PREDICT-61413061]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 105/66=1.59 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +82.18% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $37,026 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 105/66=1.59 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.846%, max drawdown -36.029%, 30m change 2.308%, first touch SL, hypothetical exit BREAKEVEN 0.753% → WIN
