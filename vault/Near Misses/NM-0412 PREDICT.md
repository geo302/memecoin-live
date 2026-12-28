---
near_miss: "NM-0412"
symbol: "PREDICT"
contract: "0x2E91CC4530E3668598405e5Cbb29d2417A000b07"
detected_at: "2026-12-11T08:11:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 198/124=1.60 (need >=2)"
margin_diff: -0.403
margin_diff_pct: -20.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.289
max_drawdown_pct: -21.921
chg_30m_pct: 8.908
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.247
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0412 PREDICT

Coin: [[PREDICT-2e910b07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 198/124=1.60 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +55.97% (need +50..+300), 1h +244% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.36 (need >=0.82)
- [[Rule F3]] PASS: liq $39,451 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 198/124=1.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.289%, max drawdown -21.921%, 30m change 8.908%, first touch SL, hypothetical exit STOP -14.247% → LOSS
