---
near_miss: "NM-3811"
symbol: "BWORLD"
contract: "0x141b2c3abe484c66D8EE96BA1E6D778206401882"
detected_at: "2026-12-23T05:53:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/58=1.28 (need >=2)"
margin_diff: -0.724
margin_diff_pct: -36.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.685
max_drawdown_pct: -9.802
chg_30m_pct: 9.685
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.588
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3811 BWORLD

Coin: [[BWORLD-141b1882]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/58=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $39,562 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/58=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.685%, max drawdown -9.802%, 30m change 9.685%, first touch SL, hypothetical exit STOP -11.588% → LOSS
