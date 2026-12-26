---
near_miss: "NM-3739"
symbol: "ACCELERATE"
contract: "0xfdf6a7d69442446d7AAF0be7316D958C10f51657"
detected_at: "2026-12-23T01:24:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/64=1.05 (need >=2)"
margin_diff: -0.953
margin_diff_pct: -47.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 46.042
max_drawdown_pct: 0.0
chg_30m_pct: 46.042
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 43.15
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3739 ACCELERATE

Coin: [[ACCELERATE-fdf61657]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/64=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $36,327 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/64=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 46.042%, max drawdown 0.0%, 30m change 46.042%, first touch TP, hypothetical exit TP 43.15% → WIN
