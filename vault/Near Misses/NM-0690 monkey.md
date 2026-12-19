---
near_miss: "NM-0690"
symbol: "monkey"
contract: "0xCBed45124BF35E5D059DD399A4ECa72c9b3b7FcB"
detected_at: "2026-12-14T02:36:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/51=1.61 (need >=2)"
margin_diff: -0.392
margin_diff_pct: -19.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.463
max_drawdown_pct: -3.793
chg_30m_pct: 0.463
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.527
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0690 monkey

Coin: [[monkey-cbed7fcb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/51=1.61 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +593% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.26 (need >=0.82)
- [[Rule F3]] PASS: liq $25,361 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/51=1.61 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.463%, max drawdown -3.793%, 30m change 0.463%, first touch neither, hypothetical exit F6_TIME -1.527% → LOSS
