---
near_miss: "NM-2386"
symbol: "INSTAR"
contract: "0x4B6EFC4Cb2d4671b9e2527612f2a417Cb1969BDb"
detected_at: "2026-12-19T16:29:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/69=1.20 (need >=2)"
margin_diff: -0.797
margin_diff_pct: -39.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.809
max_drawdown_pct: 0.0
chg_30m_pct: 21.809
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.397
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2386 INSTAR

Coin: [[INSTAR-4b6e9bdb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/69=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +166% (need +50..+300), 1h +166% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $38,234 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/69=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.809%, max drawdown 0.0%, 30m change 21.809%, first touch TP, hypothetical exit TP 19.397% → WIN
