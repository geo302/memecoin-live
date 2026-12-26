---
near_miss: "NM-3723"
symbol: "SOLG"
contract: "0xEaD948A5041e27cBaC424A237CE3D6A6ABB88B45"
detected_at: "2026-12-23T00:24:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/60=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -18.54
chg_30m_pct: -18.54
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -20.153
hypothetical_outcome: "LOSS"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3723 SOLG

Coin: [[SOLG-ead98b45]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/60=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +255% (need +50..+300), 1h +255% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $43,069 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/60=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -18.54%, 30m change -18.54%, first touch SL, hypothetical exit STOP -20.153% → LOSS
