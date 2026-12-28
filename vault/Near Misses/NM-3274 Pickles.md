---
near_miss: "NM-3274"
symbol: "Pickles"
contract: "0xAf804c67c1809deB5866772838672c99b47f0701"
detected_at: "2026-12-21T21:12:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 329/244=1.35 (need >=2)"
margin_diff: -0.652
margin_diff_pct: -32.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 77.659
max_drawdown_pct: -30.161
chg_30m_pct: -2.249
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -28.994
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3274 Pickles

Coin: [[Pickles-af800701]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 329/244=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +75.47% (need +50..+300), 1h +1409% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.67 (need >=0.82)
- [[Rule F3]] PASS: liq $28,279 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 329/244=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 77.659%, max drawdown -30.161%, 30m change -2.249%, first touch SL, hypothetical exit STOP -28.994% → LOSS
