---
near_miss: "NM-2312"
symbol: "VYCKA"
contract: "0x54a59FF36e69DdC98002BB4DeA2039ffc5b3C451"
detected_at: "2026-12-19T12:24:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 168/132=1.27 (need >=2)"
margin_diff: -0.727
margin_diff_pct: -36.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -23.673
chg_30m_pct: -7.692
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -25.184
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2312 VYCKA

Coin: [[VYCKA-54a5c451]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 168/132=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +240% (need +50..+300), 1h +1022% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.74 (need >=0.82)
- [[Rule F3]] PASS: liq $33,903 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 168/132=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -23.673%, 30m change -7.692%, first touch SL, hypothetical exit STOP -25.184% → LOSS
