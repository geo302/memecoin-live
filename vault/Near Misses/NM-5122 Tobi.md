---
near_miss: "NM-5122"
symbol: "Tobi"
contract: "0xdf60c8eda31596d3a811899284320c703abf3a3b"
detected_at: "2026-12-26T11:59:18-05:00"
failed_check: "F3"
failed_detail: "liq $17,132 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -2868
margin_diff_pct: -14.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.218
max_drawdown_pct: -2.74
chg_30m_pct: 3.218
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.666
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-5122 Tobi

Coin: [[Tobi-df603a3b]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $17,132 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +279.95% (need +50..+300), 1h +279.95% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.69 (need >=0.82)
- [[Rule F3]] FAIL: liq $17,132 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 89/39=2.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.218%, max drawdown -2.74%, 30m change 3.218%, first touch neither, hypothetical exit F6_TIME -4.666% → LOSS
