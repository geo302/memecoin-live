---
near_miss: "NM-1081"
symbol: "MAX"
contract: "0x5188f263505413fb66925446ad2484708fd05ebf"
detected_at: "2026-12-16T10:32:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/57=1.12 (need >=2)"
margin_diff: -0.877
margin_diff_pct: -43.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.921
max_drawdown_pct: -24.754
chg_30m_pct: 33.921
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -26.244
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1081 MAX

Coin: [[MAX-51885ebf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/57=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +141.76% (need +50..+300), 1h +141.76% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $27,001 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/57=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.921%, max drawdown -24.754%, 30m change 33.921%, first touch SL, hypothetical exit STOP -26.244% → LOSS
