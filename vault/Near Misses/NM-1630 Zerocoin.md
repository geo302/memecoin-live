---
near_miss: "NM-1630"
symbol: "Zerocoin"
contract: "0xD8c60a11A836F5e41D416bC18473dDCfF4Ea7925"
detected_at: "2026-12-18T00:10:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/60=1.18 (need >=2)"
margin_diff: -0.817
margin_diff_pct: -40.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.474
max_drawdown_pct: 0.0
chg_30m_pct: 14.474
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.207
hypothetical_outcome: "WIN"
smart_wallet_count: 15
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1630 Zerocoin

Coin: [[Zerocoin-d8c67925]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/60=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $37,072 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/60=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.474%, max drawdown 0.0%, 30m change 14.474%, first touch neither, hypothetical exit TIME_30M 12.207% → WIN
