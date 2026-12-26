---
near_miss: "NM-4006"
symbol: "BuyBack"
contract: "0x4F1A5EA0BB52d8C2BF391c3E8299A211Fe6e45A7"
detected_at: "2026-12-23T18:20:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/76=1.09 (need >=2)"
margin_diff: -0.908
margin_diff_pct: -45.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.52
max_drawdown_pct: 0.0
chg_30m_pct: 24.52
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.054
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4006 BuyBack

Coin: [[BuyBack-4f1a45a7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/76=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $38,470 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/76=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.52%, max drawdown 0.0%, 30m change 24.52%, first touch TP, hypothetical exit TP 22.054% → WIN
