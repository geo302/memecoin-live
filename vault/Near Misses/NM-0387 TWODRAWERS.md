---
near_miss: "NM-0387"
symbol: "TWODRAWERS"
contract: "0x43642C758F0ac01dA21ca2Fe7202b617c80aE98C"
detected_at: "2026-12-10T07:24:00-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.211
margin_diff_pct: -25.73
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.55
max_drawdown_pct: -0.388
chg_30m_pct: 1.55
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.461
hypothetical_outcome: "LOSS"
smart_wallet_count: 47
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0387 TWODRAWERS

Coin: [[TWODRAWERS-4364e98c]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +250% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $22,103 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 89/42=2.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.55%, max drawdown -0.388%, 30m change 1.55%, first touch neither, hypothetical exit F6_TIME -0.461% → LOSS
