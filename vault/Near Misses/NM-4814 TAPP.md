---
near_miss: "NM-4814"
symbol: "TAPP"
contract: "0xeeE8Ea29389B9dC655F4B54aD16681F41b6566c3"
detected_at: "2026-12-25T18:50:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/75=1.16 (need >=2)"
margin_diff: -0.84
margin_diff_pct: -42.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.869
max_drawdown_pct: 0.0
chg_30m_pct: 24.869
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.397
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4814 TAPP

Coin: [[TAPP-eee866c3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/75=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +220% (need +50..+300), 1h +220% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $42,790 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/75=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.869%, max drawdown 0.0%, 30m change 24.869%, first touch TP, hypothetical exit TP 22.397% → WIN
