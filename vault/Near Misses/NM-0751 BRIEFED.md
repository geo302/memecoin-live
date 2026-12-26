---
near_miss: "NM-0751"
symbol: "BRIEFED"
contract: "0xaB9303Cc205ecFA2E1944b21082472d914ef2286"
detected_at: "2026-12-15T07:20:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/73=1.15 (need >=2)"
margin_diff: -0.849
margin_diff_pct: -42.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.086
chg_30m_pct: -1.086
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.045
hypothetical_outcome: "LOSS"
smart_wallet_count: 4
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0751 BRIEFED

Coin: [[BRIEFED-ab932286]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/73=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $32,841 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/73=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.086%, 30m change -1.086%, first touch neither, hypothetical exit F6_TIME -3.045% → LOSS
