---
near_miss: "NM-2849"
symbol: "FROGBOY"
contract: "0x8c37E1d918e0dbf207Cbb50f92bf2839a14264E9"
detected_at: "2026-12-20T15:39:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/80=1.07 (need >=2)"
margin_diff: -0.925
margin_diff_pct: -46.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.379
max_drawdown_pct: -11.988
chg_30m_pct: -11.988
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.73
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2849 FROGBOY

Coin: [[FROGBOY-8c3764e9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/80=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $38,764 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/80=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.379%, max drawdown -11.988%, 30m change -11.988%, first touch SL, hypothetical exit STOP -13.73% → LOSS
