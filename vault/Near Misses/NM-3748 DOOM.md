---
near_miss: "NM-3748"
symbol: "DOOM"
contract: "0xf5DB4C585CA1310339F63fa1BB15215d6989327C"
detected_at: "2026-12-23T01:53:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 104/84=1.24 (need >=2)"
margin_diff: -0.762
margin_diff_pct: -38.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -14.783
chg_30m_pct: -14.783
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.916
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3748 DOOM

Coin: [[DOOM-f5db327c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 104/84=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +242% (need +50..+300), 1h +242% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.34 (need >=0.82)
- [[Rule F3]] PASS: liq $42,322 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 104/84=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.82 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -14.783%, 30m change -14.783%, first touch SL, hypothetical exit STOP -14.916% → LOSS
