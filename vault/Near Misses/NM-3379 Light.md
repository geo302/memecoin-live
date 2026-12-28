---
near_miss: "NM-3379"
symbol: "Light"
contract: "0x6fb1B2a714Edb0651897B7bAD2eABD3b2D9A8eab"
detected_at: "2026-12-22T03:10:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/60=1.17 (need >=2)"
margin_diff: -0.833
margin_diff_pct: -41.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.236
max_drawdown_pct: 0.0
chg_30m_pct: 12.251
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.028
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3379 Light

Coin: [[Light-6fb18eab]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/60=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $34,999 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/60=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.236%, max drawdown 0.0%, 30m change 12.251%, first touch neither, hypothetical exit TIME_30M 10.028% → WIN
