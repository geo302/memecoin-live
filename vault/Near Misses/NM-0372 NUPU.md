---
near_miss: "NM-0372"
symbol: "NUPU"
contract: "0x1F3781243418C577FCB59F113e44511e65B92d44"
detected_at: "2026-12-10T04:43:05-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.205
margin_diff_pct: -25.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.389
max_drawdown_pct: 0.0
chg_30m_pct: 7.389
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.263
hypothetical_outcome: "WIN"
smart_wallet_count: 39
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0372 NUPU

Coin: [[NUPU-1f372d44]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +247% (need +50..+300), 1h +247% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $21,830 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 83/40=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.77 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.389%, max drawdown 0.0%, 30m change 7.389%, first touch neither, hypothetical exit F6_TIME 5.263% → WIN
