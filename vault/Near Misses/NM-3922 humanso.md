---
near_miss: "NM-3922"
symbol: "humanso"
contract: "0xeBe13F8cE7D1bc019881f0b1574742852778379a"
detected_at: "2026-12-23T13:03:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/60=1.13 (need >=2)"
margin_diff: -0.867
margin_diff_pct: -43.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 49.791
max_drawdown_pct: 0.0
chg_30m_pct: 49.791
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.354
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3922 humanso

Coin: [[humanso-ebe1379a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/60=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +153% (need +50..+300), 1h +153% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $36,183 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/60=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 49.791%, max drawdown 0.0%, 30m change 49.791%, first touch TP, hypothetical exit TP 22.354% → WIN
