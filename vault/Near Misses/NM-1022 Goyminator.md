---
near_miss: "NM-1022"
symbol: "Goyminator"
contract: "0xf73ee387154c047D7Cb07E64810Fb00920e13e5c"
detected_at: "2026-12-16T05:10:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/61=1.21 (need >=2)"
margin_diff: -0.787
margin_diff_pct: -39.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.272
max_drawdown_pct: 0.0
chg_30m_pct: 31.275
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.514
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1022 Goyminator

Coin: [[Goyminator-f73e3e5c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/61=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +146% (need +50..+300), 1h +146% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $32,260 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/61=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.272%, max drawdown 0.0%, 30m change 31.275%, first touch TP, hypothetical exit TP 36.514% → WIN
