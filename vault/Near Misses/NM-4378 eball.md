---
near_miss: "NM-4378"
symbol: "eˣball"
contract: "0x9d13544e74f6EEB35771A119ed99838625cADD3c"
detected_at: "2026-12-24T15:50:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/67=1.24 (need >=2)"
margin_diff: -0.761
margin_diff_pct: -38.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -10.82
chg_30m_pct: -10.82
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.586
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4378 eball

Coin: [[eball-9d13dd3c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/67=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +268% (need +50..+300), 1h +268% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $44,484 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/67=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -10.82%, 30m change -10.82%, first touch SL, hypothetical exit STOP -12.586% → LOSS
