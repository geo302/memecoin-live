---
near_miss: "NM-4191"
symbol: "ZECT"
contract: "0x17558Cf1495F323A81d35Be024AB0aFa97A14aC7"
detected_at: "2026-12-24T04:49:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/48=1.40 (need >=2)"
margin_diff: -0.604
margin_diff_pct: -30.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.511
max_drawdown_pct: -9.506
chg_30m_pct: 3.759
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.298
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4191 ZECT

Coin: [[ZECT-17554ac7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/48=1.40 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $41,925 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/48=1.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.511%, max drawdown -9.506%, 30m change 3.759%, first touch SL, hypothetical exit STOP -11.298% → LOSS
