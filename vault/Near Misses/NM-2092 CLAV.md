---
near_miss: "NM-2092"
symbol: "CLAV"
contract: "0x5502B3471802a636078f74Bd409c44Cb427ED2a7"
detected_at: "2026-12-19T02:14:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/73=1.14 (need >=2)"
margin_diff: -0.863
margin_diff_pct: -43.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.346
max_drawdown_pct: 0.0
chg_30m_pct: 12.901
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.923
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2092 CLAV

Coin: [[CLAV-5502d2a7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/73=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $39,074 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/73=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.346%, max drawdown 0.0%, 30m change 12.901%, first touch TP, hypothetical exit TP 19.923% → WIN
