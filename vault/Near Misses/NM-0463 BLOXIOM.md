---
near_miss: "NM-0463"
symbol: "BLOXIOM"
contract: "0x1CA8333f5b1fFceC737F0f456f52e73fc87aBd3c"
detected_at: "2026-12-12T10:17:21-05:00"
failed_check: "F1"
failed_detail: "5m +509% (need +50..+300), 1h +509% (need <= +3500)"
margin_diff: 209.0
margin_diff_pct: 69.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.137
max_drawdown_pct: -5.321
chg_30m_pct: 0.137
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.846
hypothetical_outcome: "LOSS"
smart_wallet_count: 23
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0463 BLOXIOM

Coin: [[BLOXIOM-1ca8bd3c]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +509% (need +50..+300), 1h +509% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +509% (need +50..+300), 1h +509% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $23,639 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/33=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.137%, max drawdown -5.321%, 30m change 0.137%, first touch neither, hypothetical exit F6_TIME -1.846% → LOSS
