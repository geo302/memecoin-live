---
near_miss: "NM-3754"
symbol: "DIA"
contract: "0x6ED98A5B6e3790bb18c25d41e0d9ebdbF274bb07"
detected_at: "2026-12-23T02:16:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 123/65=1.89 (need >=2)"
margin_diff: -0.108
margin_diff_pct: -5.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.448
max_drawdown_pct: -21.938
chg_30m_pct: 19.945
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.495
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3754 DIA

Coin: [[DIA-6ed9bb07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 123/65=1.89 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +99.8% (need +50..+300), 1h +235% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $40,628 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 123/65=1.89 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.448%, max drawdown -21.938%, 30m change 19.945%, first touch SL, hypothetical exit STOP -16.495% → LOSS
