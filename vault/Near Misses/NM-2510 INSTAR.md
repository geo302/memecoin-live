---
near_miss: "NM-2510"
symbol: "INSTAR"
contract: "0xa0DD6158046a9FB755D24dD2ec0789e109a1CFa4"
detected_at: "2026-12-19T22:44:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 127/100=1.27 (need >=2)"
margin_diff: -0.73
margin_diff_pct: -36.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -14.294
chg_30m_pct: -14.294
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.992
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2510 INSTAR

Coin: [[INSTAR-a0ddcfa4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 127/100=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +899% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.72 (need >=0.82)
- [[Rule F3]] PASS: liq $31,785 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 127/100=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -14.294%, 30m change -14.294%, first touch SL, hypothetical exit STOP -15.992% → LOSS
