---
near_miss: "NM-3966"
symbol: "VIOLET"
contract: "0x66AcF68cFbC22052eC93Df9eCB3C9D2519908c15"
detected_at: "2026-12-23T15:52:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/57=1.32 (need >=2)"
margin_diff: -0.684
margin_diff_pct: -34.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.518
max_drawdown_pct: -11.152
chg_30m_pct: 1.518
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.911
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3966 VIOLET

Coin: [[VIOLET-66ac8c15]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/57=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +234% (need +50..+300), 1h +234% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $41,783 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/57=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.518%, max drawdown -11.152%, 30m change 1.518%, first touch SL, hypothetical exit STOP -12.911% → LOSS
