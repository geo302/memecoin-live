---
near_miss: "NM-1199"
symbol: "Jarhead"
contract: "0xdA4a28A8438714FD9a08d3e7D21ec939Ac781540"
detected_at: "2026-12-16T19:47:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/56=1.20 (need >=2)"
margin_diff: -0.804
margin_diff_pct: -40.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -10.339
chg_30m_pct: -9.629
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.115
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1199 Jarhead

Coin: [[Jarhead-da4a1540]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/56=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +146% (need +50..+300), 1h +146% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $32,359 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/56=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -10.339%, 30m change -9.629%, first touch SL, hypothetical exit STOP -12.115% → LOSS
