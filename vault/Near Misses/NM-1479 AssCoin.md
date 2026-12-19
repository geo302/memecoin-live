---
near_miss: "NM-1479"
symbol: "AssCoin"
contract: "0x4ed1661d43B6515B58713Aa844BdDa6fEf3ff80E"
detected_at: "2026-12-17T14:12:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/54=1.28 (need >=2)"
margin_diff: -0.722
margin_diff_pct: -36.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.911
max_drawdown_pct: 0.0
chg_30m_pct: 12.352
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.127
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1479 AssCoin

Coin: [[AssCoin-4ed1f80e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/54=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +187% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $37,889 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/54=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.911%, max drawdown 0.0%, 30m change 12.352%, first touch neither, hypothetical exit TIME_30M 10.127% → WIN
