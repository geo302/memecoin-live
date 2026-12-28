---
near_miss: "NM-0180"
symbol: "灭霸"
contract: "0x8199c1958743Ddfca1ccCe7cb5c90DF3F60b4777"
detected_at: "2026-12-06T07:23:54-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.216
margin_diff_pct: -26.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.289
max_drawdown_pct: -3.384
chg_30m_pct: 0.289
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.697
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0180 coin

Coin: [[coin-81994777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $22,431 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 92/43=2.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.88 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.289%, max drawdown -3.384%, 30m change 0.289%, first touch neither, hypothetical exit F6_TIME -1.697% → LOSS
