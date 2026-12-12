---
near_miss: "NM-0302"
symbol: "Base 人生"
contract: "0xB4B8763e021a7B7dADD5E041B4E3BE98787E7ea2"
detected_at: "2026-12-08T20:16:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 903/663=1.36 (need >=2)"
margin_diff: -0.638
margin_diff_pct: -31.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.252
max_drawdown_pct: -52.175
chg_30m_pct: -3.117
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -23.625
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0302 Base

Coin: [[Base-b4b87ea2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 903/663=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +54.65% (need +50..+300), 1h +268% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 11.05 (need >=0.82)
- [[Rule F3]] PASS: liq $27,961 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 903/663=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.72 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, top10 10.3%, LP locked 100% (info only, not a gate), hp no]

## 30-minute tracking
status done, max gain 15.252%, max drawdown -52.175%, 30m change -3.117%, first touch SL, hypothetical exit STOP -23.625% → LOSS
