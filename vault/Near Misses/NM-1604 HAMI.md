---
near_miss: "NM-1604"
symbol: "HAMI"
contract: "0xc7030087BEbc8ABc4d636f160F9bdcb326b9f03B"
detected_at: "2026-12-17T21:56:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/68=1.19 (need >=2)"
margin_diff: -0.809
margin_diff_pct: -40.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -9.408
chg_30m_pct: -9.408
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.202
hypothetical_outcome: "LOSS"
smart_wallet_count: 38
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1604 HAMI

Coin: [[HAMI-c703f03b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/68=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +223% (need +50..+300), 1h +223% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $38,367 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/68=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -9.408%, 30m change -9.408%, first touch SL, hypothetical exit STOP -11.202% → LOSS
