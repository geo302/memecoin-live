---
near_miss: "NM-0628"
symbol: "MiaoMiao"
contract: "0x5d8720a98380c63988864f118D136796dd3108cd"
detected_at: "2026-12-13T11:26:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/51=1.71 (need >=2)"
margin_diff: -0.294
margin_diff_pct: -14.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.038
max_drawdown_pct: -5.283
chg_30m_pct: 1.038
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.963
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0628 MiaoMiao

Coin: [[MiaoMiao-5d8708cd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/51=1.71 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +78.6% (need +50..+300), 1h +581% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.54 (need >=0.82)
- [[Rule F3]] PASS: liq $25,030 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/51=1.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.038%, max drawdown -5.283%, 30m change 1.038%, first touch neither, hypothetical exit F6_TIME -0.963% → LOSS
