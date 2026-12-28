---
near_miss: "NM-0650"
symbol: "ERUC"
contract: "0xac6c883dcfE894434C23E57870eFBdbf799D17a0"
detected_at: "2026-12-13T15:13:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/50=1.62 (need >=2)"
margin_diff: -0.38
margin_diff_pct: -19.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.151
max_drawdown_pct: -9.389
chg_30m_pct: 1.151
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.183
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0650 ERUC

Coin: [[ERUC-ac6c17a0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/50=1.62 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +91.37% (need +50..+300), 1h +626% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.45 (need >=0.82)
- [[Rule F3]] PASS: liq $25,861 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/50=1.62 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.151%, max drawdown -9.389%, 30m change 1.151%, first touch SL, hypothetical exit STOP -11.183% → LOSS
