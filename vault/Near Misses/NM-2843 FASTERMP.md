---
near_miss: "NM-2843"
symbol: "FASTERMP"
contract: "0xfe30Eb4797f1adA95080eC4d995c60bFB8c09A68"
detected_at: "2026-12-20T15:24:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/71=1.18 (need >=2)"
margin_diff: -0.817
margin_diff_pct: -40.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -9.674
chg_30m_pct: -9.674
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.462
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2843 FASTERMP

Coin: [[FASTERMP-fe309a68]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/71=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $39,342 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/71=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -9.674%, 30m change -9.674%, first touch SL, hypothetical exit STOP -11.462% → LOSS
