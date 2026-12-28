---
near_miss: "NM-2055"
symbol: "Santa"
contract: "0x94F254F057Ffc7aF89cA1327a4CEd671C580de53"
detected_at: "2026-12-19T00:36:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 114/75=1.52 (need >=2)"
margin_diff: -0.48
margin_diff_pct: -24.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -0.729
chg_30m_pct: -0.729
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.695
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2055 Santa

Coin: [[Santa-94f2de53]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 114/75=1.52 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +156% (need +50..+300), 1h +653% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.59 (need >=0.82)
- [[Rule F3]] PASS: liq $27,761 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 114/75=1.52 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -0.729%, 30m change -0.729%, first touch neither, hypothetical exit F6_TIME -2.695% → LOSS
