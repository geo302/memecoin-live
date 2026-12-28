---
near_miss: "NM-0445"
symbol: "ASTRA"
contract: "0xed0c70f85aae1432e932410eb591b8721b26eb07"
detected_at: "2026-12-11T23:28:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/43=1.79 (need >=2)"
margin_diff: -0.209
margin_diff_pct: -10.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.54
max_drawdown_pct: -27.617
chg_30m_pct: 26.053
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.844
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0445 ASTRA

Coin: [[ASTRA-ed0ceb07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/43=1.79 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +122.82% (need +50..+300), 1h +185.31% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $36,223 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/43=1.79 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.54%, max drawdown -27.617%, 30m change 26.053%, first touch SL, hypothetical exit STOP -11.844% → LOSS
