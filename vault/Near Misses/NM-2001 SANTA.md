---
near_miss: "NM-2001"
symbol: "SANTA"
contract: "0x3da89d0EE2084c1f99f60f42d5C0108fdceA644D"
detected_at: "2026-12-18T21:54:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/59=1.12 (need >=2)"
margin_diff: -0.881
margin_diff_pct: -44.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.892
max_drawdown_pct: -15.352
chg_30m_pct: 19.892
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.029
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2001 SANTA

Coin: [[SANTA-3da8644d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/59=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $39,563 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/59=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.892%, max drawdown -15.352%, 30m change 19.892%, first touch SL, hypothetical exit STOP -17.029% → LOSS
