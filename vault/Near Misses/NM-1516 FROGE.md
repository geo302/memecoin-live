---
near_miss: "NM-1516"
symbol: "FROGE"
contract: "0x2483941A39d4ACD27E71E467845f1995896da5cE"
detected_at: "2026-12-17T16:22:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/66=1.24 (need >=2)"
margin_diff: -0.758
margin_diff_pct: -37.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.606
max_drawdown_pct: 0.0
chg_30m_pct: 1.606
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.406
hypothetical_outcome: "LOSS"
smart_wallet_count: 33
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1516 FROGE

Coin: [[FROGE-2483a5ce]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/66=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +201% (need +50..+300), 1h +201% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $38,804 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/66=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.606%, max drawdown 0.0%, 30m change 1.606%, first touch neither, hypothetical exit F6_TIME -0.406% → LOSS
