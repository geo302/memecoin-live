---
near_miss: "NM-1569"
symbol: "Ollie"
contract: "0x95954B3455F8c8cF69b3F595e4b699654EC50801"
detected_at: "2026-12-17T19:21:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/82=1.06 (need >=2)"
margin_diff: -0.939
margin_diff_pct: -46.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -14.232
chg_30m_pct: -0.062
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.931
hypothetical_outcome: "LOSS"
smart_wallet_count: 34
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1569 Ollie

Coin: [[Ollie-95950801]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/82=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +194% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $37,588 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/82=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -14.232%, 30m change -0.062%, first touch SL, hypothetical exit STOP -15.931% → LOSS
