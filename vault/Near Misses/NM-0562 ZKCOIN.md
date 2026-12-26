---
near_miss: "NM-0562"
symbol: "ZKCOIN"
contract: "0xb1f797733DEcB498Ac2aBCcE724E087682a3B597"
detected_at: "2026-12-13T01:21:37-05:00"
failed_check: "F1"
failed_detail: "5m +468% (need +50..+300), 1h +468% (need <= +3500)"
margin_diff: 168.0
margin_diff_pct: 56.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.279
max_drawdown_pct: 0.0
chg_30m_pct: 16.279
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -1.871
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0562 ZKCOIN

Coin: [[ZKCOIN-b1f7b597]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +468% (need +50..+300), 1h +468% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +468% (need +50..+300), 1h +468% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $23,117 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 56/28=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.88 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.279%, max drawdown 0.0%, 30m change 16.279%, first touch neither, hypothetical exit BREAKEVEN -1.871% → LOSS
