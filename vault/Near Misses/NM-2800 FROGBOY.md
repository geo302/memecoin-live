---
near_miss: "NM-2800"
symbol: "FROGBOY"
contract: "0xd3f69652CE44858308B12f16D8105EFd4E338b46"
detected_at: "2026-12-20T13:43:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 158/142=1.11 (need >=2)"
margin_diff: -0.887
margin_diff_pct: -44.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.059
max_drawdown_pct: 0.0
chg_30m_pct: 9.059
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.899
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2800 FROGBOY

Coin: [[FROGBOY-d3f68b46]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 158/142=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +938% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.61 (need >=0.82)
- [[Rule F3]] PASS: liq $32,323 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 158/142=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.84 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.059%, max drawdown 0.0%, 30m change 9.059%, first touch neither, hypothetical exit F6_TIME 6.899% → WIN
