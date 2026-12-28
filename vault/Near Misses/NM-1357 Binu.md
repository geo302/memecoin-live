---
near_miss: "NM-1357"
symbol: "Binu"
contract: "0x6004cE5594D37D3b1c24a5798443C5c0247F5ff3"
detected_at: "2026-12-17T06:50:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/67=1.22 (need >=2)"
margin_diff: -0.776
margin_diff_pct: -38.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.266
max_drawdown_pct: 0.0
chg_30m_pct: 45.266
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.515
hypothetical_outcome: "WIN"
smart_wallet_count: 38
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1357 Binu

Coin: [[Binu-60045ff3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/67=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +187% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $36,456 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/67=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 45.266%, max drawdown 0.0%, 30m change 45.266%, first touch TP, hypothetical exit TP 27.515% → WIN
