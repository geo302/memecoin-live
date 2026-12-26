---
near_miss: "NM-3055"
symbol: "RENEE"
contract: "0x23C9CBEfAcfc5e39De5D07eae0D331b8C0A22A70"
detected_at: "2026-12-21T06:32:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 100/82=1.22 (need >=2)"
margin_diff: -0.78
margin_diff_pct: -39.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -6.115
chg_30m_pct: -0.337
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.311
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3055 RENEE

Coin: [[RENEE-23c92a70]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 100/82=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +270% (need +50..+300), 1h +270% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $43,185 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 100/82=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -6.115%, 30m change -0.337%, first touch neither, hypothetical exit F6_TIME -2.311% → LOSS
