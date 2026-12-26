---
near_miss: "NM-1813"
symbol: "Rattle"
contract: "0xa8d6Ac843d9F833aeB6e1AB0E12811228a868AAb"
detected_at: "2026-12-18T12:24:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/57=1.65 (need >=2)"
margin_diff: -0.351
margin_diff_pct: -17.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.952
chg_30m_pct: -0.086
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.064
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1813 Rattle

Coin: [[Rattle-a8d68aab]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/57=1.65 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +170% (need +50..+300), 1h +641% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.48 (need >=0.82)
- [[Rule F3]] PASS: liq $26,355 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/57=1.65 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.78 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.952%, 30m change -0.086%, first touch neither, hypothetical exit F6_TIME -2.064% → LOSS
