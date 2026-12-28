---
near_miss: "NM-2019"
symbol: "Santa"
contract: "0x98C40156B60D297fe02c596b8da264289e00c4Ae"
detected_at: "2026-12-18T22:51:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/98=0.93 (need >=2)"
margin_diff: -1.071
margin_diff_pct: -53.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.255
chg_30m_pct: -2.255
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.19
hypothetical_outcome: "LOSS"
smart_wallet_count: 20
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2019 Santa

Coin: [[Santa-98c4c4ae]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/98=0.93 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $39,233 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/98=0.93 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.255%, 30m change -2.255%, first touch neither, hypothetical exit F6_TIME -4.19% → LOSS
