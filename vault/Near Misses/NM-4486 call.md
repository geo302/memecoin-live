---
near_miss: "NM-4486"
symbol: "call"
contract: "0xf8D88BDc64143A2ae9820591cd513D789fF6c5F3"
detected_at: "2026-12-24T21:49:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/57=1.21 (need >=2)"
margin_diff: -0.789
margin_diff_pct: -39.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.827
max_drawdown_pct: -12.439
chg_30m_pct: 30.827
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.173
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4486 call

Coin: [[call-f8d8c5f3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/57=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +214% (need +50..+300), 1h +214% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $41,689 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/57=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.827%, max drawdown -12.439%, 30m change 30.827%, first touch SL, hypothetical exit STOP -14.173% → LOSS
