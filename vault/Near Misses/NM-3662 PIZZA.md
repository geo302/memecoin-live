---
near_miss: "NM-3662"
symbol: "PIZZA"
contract: "0x398aAb8eCb8BF8012223c33a4f4869d16C86cccc"
detected_at: "2026-12-22T20:49:28-05:00"
failed_check: "F3"
failed_detail: "liq $18,622 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -1378
margin_diff_pct: -6.89
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -48.661
chg_30m_pct: -41.397
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.229
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-3662 PIZZA

Coin: [[PIZZA-398acccc]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $18,622 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +90.7% (need +50..+300), 1h +378% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] FAIL: liq $18,622 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 201/75=2.68 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, top10 23.1%, LP locked 0% (info only, not a gate), hp no]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -48.661%, 30m change -41.397%, first touch SL, hypothetical exit STOP -14.229% → LOSS
