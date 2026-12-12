---
near_miss: "NM-0315"
symbol: "土狗"
contract: "0xb3361019a3790BdBf39F908Ae86102449d7Ffe56"
detected_at: "2026-12-09T07:51:28-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.51 (need >=0.82)"
margin_diff: -0.308
margin_diff_pct: -37.56
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.09
max_drawdown_pct: 0.0
chg_30m_pct: 1.09
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.912
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0315 coin

Coin: [[coin-b336fe56]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.51 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +101% (need +50..+300), 1h +101% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.51 (need >=0.82)
- [[Rule F3]] PASS: liq $26,892 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 32/16=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.09%, max drawdown 0.0%, 30m change 1.09%, first touch neither, hypothetical exit F6_TIME -0.912% → LOSS
