---
near_miss: "NM-0352"
symbol: "QEPE"
contract: "0x733B593F3947dE5469B589CdfC3E3d3610B21B07"
detected_at: "2026-12-09T21:38:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 144/77=1.87 (need >=2)"
margin_diff: -0.13
margin_diff_pct: -6.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.4
max_drawdown_pct: -22.343
chg_30m_pct: -12.102
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.382
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0352 QEPE

Coin: [[QEPE-733b1b07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 144/77=1.87 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +61.25% (need +50..+300), 1h +313% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $45,715 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 144/77=1.87 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.61 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.4%, max drawdown -22.343%, 30m change -12.102%, first touch SL, hypothetical exit STOP -13.382% → LOSS
