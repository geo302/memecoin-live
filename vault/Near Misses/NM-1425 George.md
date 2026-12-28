---
near_miss: "NM-1425"
symbol: "George"
contract: "0x93e8062D83cD43A0e768408d0d74558AE54BBb00"
detected_at: "2026-12-17T11:03:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/56=1.55 (need >=2)"
margin_diff: -0.446
margin_diff_pct: -22.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.164
max_drawdown_pct: -4.599
chg_30m_pct: 2.164
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.141
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1425 George

Coin: [[George-93e8bb00]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/56=1.55 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +95.44% (need +50..+300), 1h +618% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.49 (need >=0.82)
- [[Rule F3]] PASS: liq $25,524 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/56=1.55 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.164%, max drawdown -4.599%, 30m change 2.164%, first touch neither, hypothetical exit F6_TIME 0.141% → WIN
