---
near_miss: "NM-1634"
symbol: "MaggieCoin"
contract: "0x07E1be9E134a49ABaf20b13F54a972FeA2d00b53"
detected_at: "2026-12-18T00:23:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/55=1.13 (need >=2)"
margin_diff: -0.873
margin_diff_pct: -43.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.317
max_drawdown_pct: 0.0
chg_30m_pct: 15.397
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.112
hypothetical_outcome: "WIN"
smart_wallet_count: 7
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1634 MaggieCoin

Coin: [[MaggieCoin-07e10b53]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/55=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +136% (need +50..+300), 1h +136% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $32,868 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/55=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.317%, max drawdown 0.0%, 30m change 15.397%, first touch neither, hypothetical exit TIME_30M 13.112% → WIN
