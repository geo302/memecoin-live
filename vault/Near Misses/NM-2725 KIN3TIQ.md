---
near_miss: "NM-2725"
symbol: "KIN3TIQ"
contract: "0xCBAb6CA65e2D16B25458bc24977C09904cA4442a"
detected_at: "2026-12-20T10:27:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/72=1.07 (need >=2)"
margin_diff: -0.931
margin_diff_pct: -46.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.361
max_drawdown_pct: 0.0
chg_30m_pct: 0.361
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.627
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2725 KIN3TIQ

Coin: [[KIN3TIQ-cbab442a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/72=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $39,119 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/72=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.361%, max drawdown 0.0%, 30m change 0.361%, first touch neither, hypothetical exit F6_TIME -1.627% → LOSS
