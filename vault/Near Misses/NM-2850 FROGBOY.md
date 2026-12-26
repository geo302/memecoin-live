---
near_miss: "NM-2850"
symbol: "FROGBOY"
contract: "0x8f4C8adc6db01F0726f044E610C4472127337768"
detected_at: "2026-12-20T15:43:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 102/78=1.31 (need >=2)"
margin_diff: -0.692
margin_diff_pct: -34.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -11.319
chg_30m_pct: -11.319
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.075
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2850 FROGBOY

Coin: [[FROGBOY-8f4c7768]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 102/78=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +285% (need +50..+300), 1h +285% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $45,741 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 102/78=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -11.319%, 30m change -11.319%, first touch SL, hypothetical exit STOP -13.075% → LOSS
