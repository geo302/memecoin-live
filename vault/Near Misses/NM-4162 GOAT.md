---
near_miss: "NM-4162"
symbol: "GOAT"
contract: "0x33248d51Fa0c1bc991e276A37C680DEC91F833bD"
detected_at: "2026-12-24T03:29:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/54=1.28 (need >=2)"
margin_diff: -0.722
margin_diff_pct: -36.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.886
max_drawdown_pct: -12.799
chg_30m_pct: -12.799
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.526
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4162 GOAT

Coin: [[GOAT-332433bd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/54=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +284% (need +50..+300), 1h +284% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $46,077 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/54=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.886%, max drawdown -12.799%, 30m change -12.799%, first touch SL, hypothetical exit STOP -14.526% → LOSS
