---
near_miss: "NM-2715"
symbol: "KIN3TIQ"
contract: "0x04d4AB2b2030E7FF8fDc065E95d835C767215f2E"
detected_at: "2026-12-20T10:00:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/76=1.04 (need >=2)"
margin_diff: -0.961
margin_diff_pct: -48.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.094
max_drawdown_pct: -10.453
chg_30m_pct: 19.094
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.226
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2715 KIN3TIQ

Coin: [[KIN3TIQ-04d45f2e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/76=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $36,301 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/76=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.094%, max drawdown -10.453%, 30m change 19.094%, first touch SL, hypothetical exit STOP -12.226% → LOSS
