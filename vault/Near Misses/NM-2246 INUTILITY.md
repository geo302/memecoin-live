---
near_miss: "NM-2246"
symbol: "INUTILITY"
contract: "0xd265D9cE18A0b8d2FD82E43eB1ed11D6e3a120B3"
detected_at: "2026-12-19T09:16:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 128/80=1.60 (need >=2)"
margin_diff: -0.4
margin_diff_pct: -20.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -0.054
chg_30m_pct: -0.054
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.033
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2246 INUTILITY

Coin: [[INUTILITY-d26520b3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 128/80=1.60 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +104% (need +50..+300), 1h +1034% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.64 (need >=0.82)
- [[Rule F3]] PASS: liq $34,193 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 128/80=1.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.84 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -0.054%, 30m change -0.054%, first touch neither, hypothetical exit F6_TIME -2.033% → LOSS
