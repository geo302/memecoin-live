---
near_miss: "NM-2844"
symbol: "FROGBOY"
contract: "0x2Ed5DA7b78Fed711f54471a36b8897d70307881a"
detected_at: "2026-12-20T15:27:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/71=1.08 (need >=2)"
margin_diff: -0.915
margin_diff_pct: -45.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.247
max_drawdown_pct: 0.0
chg_30m_pct: 23.247
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.806
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2844 FROGBOY

Coin: [[FROGBOY-2ed5881a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/71=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $38,479 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/71=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.247%, max drawdown 0.0%, 30m change 23.247%, first touch TP, hypothetical exit TP 20.806% → WIN
