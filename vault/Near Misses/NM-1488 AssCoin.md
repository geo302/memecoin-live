---
near_miss: "NM-1488"
symbol: "AssCoin"
contract: "0xB5347054D3e224386eaE6a28c480d01443545264"
detected_at: "2026-12-17T14:46:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 106/90=1.18 (need >=2)"
margin_diff: -0.822
margin_diff_pct: -41.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.243
max_drawdown_pct: 0.0
chg_30m_pct: 5.243
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.159
hypothetical_outcome: "WIN"
smart_wallet_count: 22
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1488 AssCoin

Coin: [[AssCoin-b5345264]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 106/90=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +180% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.36 (need >=0.82)
- [[Rule F3]] PASS: liq $37,431 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 106/90=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.243%, max drawdown 0.0%, 30m change 5.243%, first touch neither, hypothetical exit F6_TIME 3.159% → WIN
