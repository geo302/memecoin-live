---
near_miss: "NM-2856"
symbol: "ETHCH"
contract: "0xE67c51E17ee33bdAc43d6CaC5Fe7323585ad72dB"
detected_at: "2026-12-20T16:09:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/60=1.20 (need >=2)"
margin_diff: -0.8
margin_diff_pct: -40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.881
max_drawdown_pct: 0.0
chg_30m_pct: 19.881
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.507
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2856 ETHCH

Coin: [[ETHCH-e67c72db]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/60=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $37,558 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/60=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.881%, max drawdown 0.0%, 30m change 19.881%, first touch neither, hypothetical exit TIME_30M 17.507% → WIN
