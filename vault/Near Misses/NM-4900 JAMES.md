---
near_miss: "NM-4900"
symbol: "JAMES"
contract: "0x057CC6823e025af0b4C4a1Dfbf847551550dE412"
detected_at: "2026-12-25T23:01:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/53=1.36 (need >=2)"
margin_diff: -0.642
margin_diff_pct: -32.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.654
max_drawdown_pct: 0.0
chg_30m_pct: 0.654
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.339
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4900 JAMES

Coin: [[JAMES-057ce412]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/53=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +187% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $39,762 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/53=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.654%, max drawdown 0.0%, 30m change 0.654%, first touch neither, hypothetical exit F6_TIME -1.339% → LOSS
