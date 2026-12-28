---
near_miss: "NM-1966"
symbol: "TRD"
contract: "0xdAd0E409F9691C7ab9f2783AD1095156F7e029fD"
detected_at: "2026-12-18T20:01:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/63=1.17 (need >=2)"
margin_diff: -0.825
margin_diff_pct: -41.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.119
max_drawdown_pct: -1.538
chg_30m_pct: 31.119
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.902
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1966 TRD

Coin: [[TRD-dad029fd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/63=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $36,432 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/63=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 31.119%, max drawdown -1.538%, 30m change 31.119%, first touch TP, hypothetical exit TP 22.902% → WIN
