---
near_miss: "NM-1801"
symbol: "KYM"
contract: "0x2ff826aFe129e9113FfF007b1B3571DA536A9478"
detected_at: "2026-12-18T11:51:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 99/100=0.99 (need >=2)"
margin_diff: -1.01
margin_diff_pct: -50.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -6.589
chg_30m_pct: -6.589
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -8.439
hypothetical_outcome: "LOSS"
smart_wallet_count: 43
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1801 KYM

Coin: [[KYM-2ff89478]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 99/100=0.99 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +220% (need +50..+300), 1h +220% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.19 (need >=0.82)
- [[Rule F3]] PASS: liq $40,449 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 99/100=0.99 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -6.589%, 30m change -6.589%, first touch neither, hypothetical exit F6_TIME -8.439% → LOSS
