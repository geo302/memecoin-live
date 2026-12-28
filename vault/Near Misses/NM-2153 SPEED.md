---
near_miss: "NM-2153"
symbol: "SPEED"
contract: "0x9Aa520a82b91fD2984Cf0FAC837117d84CB4936D"
detected_at: "2026-12-19T05:06:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 128/77=1.66 (need >=2)"
margin_diff: -0.338
margin_diff_pct: -16.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -10.705
chg_30m_pct: -10.705
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.473
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2153 SPEED

Coin: [[SPEED-9aa5936d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 128/77=1.66 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +1007% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.22 (need >=0.82)
- [[Rule F3]] PASS: liq $33,888 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 128/77=1.66 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -10.705%, 30m change -10.705%, first touch SL, hypothetical exit STOP -12.473% → LOSS
