---
near_miss: "NM-4749"
symbol: "TAPP"
contract: "0x52582b816f12f853bBa3A64BbE67C0020296841e"
detected_at: "2026-12-25T14:50:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/63=1.29 (need >=2)"
margin_diff: -0.714
margin_diff_pct: -35.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.293
max_drawdown_pct: -10.329
chg_30m_pct: 2.724
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.105
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4749 TAPP

Coin: [[TAPP-5258841e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/63=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +229% (need +50..+300), 1h +229% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $43,023 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/63=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.293%, max drawdown -10.329%, 30m change 2.724%, first touch SL, hypothetical exit STOP -12.105% → LOSS
