---
near_miss: "NM-3424"
symbol: "PILLY"
contract: "0xfDA68eE632934DF4ce1daCa314cb88BDa9642fbC"
detected_at: "2026-12-22T05:30:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/63=1.32 (need >=2)"
margin_diff: -0.683
margin_diff_pct: -34.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.635
max_drawdown_pct: 0.0
chg_30m_pct: 4.635
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.563
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3424 PILLY

Coin: [[PILLY-fda62fbc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/63=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +194% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $37,838 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/63=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.635%, max drawdown 0.0%, 30m change 4.635%, first touch neither, hypothetical exit F6_TIME 2.563% → WIN
