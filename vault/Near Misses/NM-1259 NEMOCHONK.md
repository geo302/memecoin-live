---
near_miss: "NM-1259"
symbol: "NEMOCHONK"
contract: "0xA8c2fD62edD265c131B5B339Ac4c91c3f0A391FE"
detected_at: "2026-12-17T00:25:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/56=1.16 (need >=2)"
margin_diff: -0.839
margin_diff_pct: -41.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -0.445
chg_30m_pct: -0.445
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.416
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1259 NEMOCHONK

Coin: [[NEMOCHONK-a8c291fe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/56=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +156% (need +50..+300), 1h +156% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $33,706 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/56=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -0.445%, 30m change -0.445%, first touch neither, hypothetical exit F6_TIME -2.416% → LOSS
